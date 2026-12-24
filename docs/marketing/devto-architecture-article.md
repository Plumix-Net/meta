---
# Draft for dev.to (paste the whole file into the editor). Updated 2026-12-24.
title: "Porting Flutter's framework to C#: the architecture decisions behind Plumix"
published: false
description: "A line-by-line port of Flutter's widget, element and render layers to .NET: where C# refuses to be Dart, how the core lost its last Skia reference, and what Impeller's C API does not give you."
tags: dotnet, csharp, flutter, architecture
---

[Plumix](https://plumix.net/) is a UI framework for .NET that ports Flutter's architecture to C#: `Widget`, `Element`, `RenderObject`, the gesture arena, slivers, the navigator, and the Material and Cupertino libraries on top. It runs on Android and iOS through its own hosts that draw with Impeller, Flutter's renderer, and on desktop and in the browser through Avalonia.

This post is about the decisions that shaped it. Some of them I would make again without thinking. A few were forced on me by the difference between Dart and C#, and one was reversed by a measurement.

## The shape of the system

```
  your widgets (C# or F#)
        |
  Plumix / Plumix.Material / Plumix.Cupertino
  widgets, elements, render objects, layout, paint, gestures,
  semantics, focus: no reference to any renderer or platform
        |
  internal seams: render, text, images, platform thread
        |                                   |
  Plumix.Android, Plumix.iOS          Plumix.Avalonia
  ports of the Flutter engine's       Avalonia window and input,
  embeddings, Impeller                Skia
  (GLES on Android, Metal on iOS)     (Windows, macOS, Linux, WASM)
```

It is the split Flutter has between the framework and the engine. The framework owns everything above the canvas, and a host supplies a surface, input and platform services.

## Decision 1: a port, not an interpretation

The goal is that moving a Flutter widget to C# is translation. Here is Flutter's `Spacer`:

```dart
class Spacer extends StatelessWidget {
  const Spacer({super.key, this.flex = 1}) : assert(flex > 0);

  final int flex;

  @override
  Widget build(BuildContext context) {
    return Expanded(flex: flex, child: const SizedBox.shrink());
  }
}
```

And the file Plumix ships:

```csharp
// Dart parity source: flutter/packages/flutter/lib/src/widgets/spacer.dart

public sealed class Spacer : StatelessWidget
{
    public Spacer(int flex = 1, Key? key = null) : base(key)
    {
        if (Constants.KDebugMode && !(flex > 0))
        {
            throw new AssertionError("flex must be greater than zero.");
        }

        Flex = flex;
    }

    public int Flex { get; }

    public override Widget Build(BuildContext context)
    {
        return new Expanded(flex: Flex, child: SizedBox.Shrink());
    }
}
```

The first line matters more than it looks. A strict port only stays strict if drift is visible, so the project keeps four mechanical records:

- Every framework file starts with a `// Dart parity source:` marker. A script reads the markers and generates a map from each Dart file to its C# files, tests and demos.
- Parity is defined against a pinned Flutter revision. The suite has about 28,400 tests and runs in a few minutes, and many of them are ports of Flutter's own test files, because those are the most reliable record of exact defaults.
- Every intentional difference from Flutter gets one row in a divergence registry, with a "close condition" column.
- The sample gallery exists twice, in C# and in real Flutter, and a change to one must land in the other.

There is a longer walk through two real widgets in [Porting a Flutter widget to C#](https://plumix.net/blog/port-flutter-widget-to-csharp).

## Decision 2: write down where C# is not Dart

Most of the divergence registry is boring. Two rows are not.

**Geometry is value types, with two kinds of equality.** Dart's `Offset`, `Size` and `Rect` are classes. Layout and paint create them every frame, so in C# they are `readonly struct`. That raises a question Dart never has to answer. In Dart, `==` on an offset with a NaN component is false, and ported code relies on that in setters like `if (value == _field) return;`. But .NET collections need `Equals` to be reflexive. So the operator and the method disagree on purpose:

```csharp
public static bool operator ==(Offset a, Offset b) => a.Dx == b.Dx && a.Dy == b.Dy;

public bool Equals(Offset other) => Dx.Equals(other.Dx) && Dy.Equals(other.Dy);
public override int GetHashCode() => HashCode.Combine(Dx, Dy);
```

Ported code that uses `==` behaves as it does in Dart, and `Dictionary`, `HashSet` and `Contains` keep working. This is the same split `double` has in .NET, which is the reason I trust it. It also rules out `record struct`, since a record cannot redefine `==`.

**`await` has to come back to the right thread.** A Dart isolate owns one event loop, so every `Future` continuation is a microtask on the thread that owns the widget tree. .NET resumes an `await` on whatever thread completed the task unless a `SynchronizationContext` says otherwise. So the framework installs its own context around every entry point that can start framework `async` work (both halves of a frame, the build scope, the pipeline flushes, pointer dispatch), and that context posts continuations to the framework's microtask queue. Timers are a queue on the frame clock, which tests can switch to fake time, like Flutter's `FakeAsync`.

Without this, a ported `async` method compiles and then touches the element tree from the thread pool.

## Decision 3: get the host out of the core, in two passes

Plumix started on Avalonia everywhere, and Avalonia types were in the public API: `Point`, `Rect`, `IBrush`, `FontWeight`. An inventory by reflection found geometry types alone in 1,578 public members, and 436 of the core's 2,195 public types were affected. A 1.0 release would have frozen that, and removing Avalonia later would have broken every user.

**Pass one was the public API.** I added a ratchet test first: it walks the public surface of the three packages and fails on any host type outside an allow-list that starts with the full inventory and may only shrink. Then the framework got its own `Offset`, `Size`, `Rect`, font and shader types with Dart semantics. The risky part was not the size of the change but the silent ones: Avalonia's `Rect.Contains` includes the right and bottom edges and Dart's does not, so every call that kept its name changed its meaning.

**Pass two was the assembly.** Behind the clean API, the core assembly still used 704 types and members from Avalonia, SkiaSharp and HarfBuzzSharp. A second test counts those references per package and fails both when the number grows and when it drops without the budget being lowered. It reads like this today:

```csharp
private static readonly Dictionary<string, int> Budgets = new(StringComparer.Ordinal)
{
    ["Plumix"] = 0,
    ["Plumix.Material"] = 0,
    ["Plumix.Cupertino"] = 0,
};
```

Getting from 704 to zero needed two real changes.

The first was the canvas. It recorded drawing commands as closures over Avalonia's `DrawingContext`, so a recorded picture was opaque and could be replayed by one renderer only. Now a picture is a list of typed entries made of the framework's own data, the counterpart of the engine's display list ops:

```csharp
// declarations only, bodies trimmed
internal sealed class ClipRectOp(Rect rect, ClipOp clipOp) : CanvasStateOp
internal sealed class DrawImageOp(ImageDrawKind kind, RasterImage image, Rect source, Rect destination, Paint paint)
    : CanvasOp
internal sealed class DrawPictureOp(Picture picture, Offset offset) : CanvasOp
```

A backend replays the list. The Skia backend builds its native objects on first playback and caches them in the entry, so replaying allocates nothing.

The second was path geometry. `Path` had been a wrapper over `SKPath`, and the framework needs more than drawing from it: hit testing, measuring, boolean operations for notched shapes and outlined borders. Impeller offers none of these, so they could not become a backend service. I ported them from Skia line by line: `contains`, contour measuring, perspective clipping and the path-ops boolean engine, which alone is 39 files and about 23,500 lines of C#.

The tests for that port are differential. They generate random paths and compare the managed result with native Skia: about 10,000 boolean operations in one run, with the same verbs and points on every pair. For path construction, verbs match exactly and coordinates match to a few ULP. The tolerance is there because native Skia on arm64 fuses multiply and add, so Skia itself differs between platforms.

The acceptance criterion for the whole refactor was that frames do not get slower. Same scene (a Material list of 400 cards, scrolling, on the Skia backend), before and after, medians over three interleaved runs:

| | before | after |
|---|---|---|
| framework frame, ms | 0.26–0.30 | 0.26–0.36 |
| rasterization, ms | 2.65–2.71 | 2.67–2.76 |
| allocations per frame | baseline | about +0.5% |

## Decision 4: measure the native host before committing to it

With the core free of any renderer, a host without Avalonia became possible. I did not want to bet on it in advance, so the first version was an unpublished prototype on Android with written success criteria, drawing through the C API of [Impeller](https://docs.flutter.dev/perf/impeller). Results on a Pixel 4a 5G, Release build, the same gallery app on both hosts:

| | Avalonia host | Impeller host |
|---|---|---|
| APK size | 36.2 MB | 25.7 MB |
| First frame, warm start (median of 10) | 1,086 ms | 638 ms |
| First frame without the driver's shader cache | not measured | 1,120–1,260 ms |
| Dropped frames per scroll run | 13–23 | 1–3 |
| Frame presentation interval, p90 | 33.6–50.0 ms | 16.9 ms |

The first measurement was not flattering: 1,371 ms to first frame, slower than Avalonia. Creating the Impeller context compiles every pipeline, which took 760–800 ms on the main thread. The fix was to do what Flutter's engine does and give rendering its own raster thread. The context is created there while the runtime and the framework start, the UI thread only records display lists, and frame timings travel back. Warm starts are fast because the GPU driver caches compiled shaders on disk; the first launch after install still pays for the compile.

Two more things the prototype taught me:

- Ripples were not clipped to the button shape. The EGL config, copied from a minimal example, had no depth buffer, and Impeller clips with depth and stencil on the on-screen pass. The host now asks for what Flutter asks for: 24-bit depth, 8-bit stencil and 4x MSAA.
- One gallery page laid out differently on the two hosts. A `Text("Hello")` in a zero-width box wrapped per character on Impeller and stayed on one line on Avalonia. I checked real Flutter: five lines. The new host was right and the reference backend was wrong.

## Decision 5: own the text layout

Impeller's C API can lay out paragraphs with Flutter's own text stack, and using it would have been the shortest path. But it has no placeholders for inline widgets and no selection rectangles, and without those there is no `EditableText`.

So on the native hosts HarfBuzz shapes the text, the framework breaks lines with its own code, and Impeller draws ready glyph runs. The .NET bindings are [NImpeller](https://github.com/AvaloniaUI/NImpeller), maintained by the Avalonia team. The two calls this design needs, creating a typeface from bytes and drawing glyph runs, were in its source but not in its published package, so for a while Plumix shipped its own build of the bindings. Since December the official `Avalonia.NImpeller` package has both.

Other gaps in the C API and what replaced them:

| Missing | Workaround |
|---|---|
| Reading pixels back | Android: render to an own framebuffer and `glReadPixels`. iOS: hand Impeller a stand-in drawable over a shared Metal texture |
| Variable font axes | Static instances through HarfBuzz's instancer |
| Runtime fragment shaders from source | Shader bundles precompiled with `impellerc` and matched by uniform layout |
| Nine-patch images | Nine `drawImageRect` calls |
| External textures | None yet. Video, camera and platform views are not available on the native hosts |

## Decision 6: the hosts are ports too

A UI framework on mobile is judged by the keyboard, not by the list scrolling. The parts of Flutter that deal with the platform live in the engine's embeddings, and they hold years of fixes for IME behaviour.

So the hosts follow the same rule as the framework. Android text input mirrors the engine's design: a mirrored `Editable`, an `InputConnection` adaptor that edits it inside batch edits, one state update to the framework per change. The accessibility bridge follows the engine's `AccessibilityBridge` and feeds TalkBack and VoiceOver. Keyboard, pointer conversion, autofill, predictive back and state restoration are ports of the corresponding engine classes, some with their tests.

An earlier version with my own design put the caret at the end of the field on every tap. The port did not.

For an app, all of this is one base class:

```csharp
public sealed class MainActivity : PlumixActivity
{
    protected override Widget CreateApp() => new MyApp();
}
```

## Decision 7: the version number is the upstream's

`Plumix 3.47.0` means "a port of Flutter 3.47.0, at parity". While the port was catching up it was `3.47.0-preview.N`, and fixes after parity add a fourth segment, as in `3.47.0.2`. `Plumix.Material` follows the `material_ui` package and `Plumix.Cupertino` follows `cupertino_ui` in the same way.

The cost is that the major version cannot signal my own breaking changes. In exchange, the number answers the first question a Flutter developer asks, which is "which Flutter is this?".

## What is not done

- The framework, Material and Cupertino are stable, but the ports of `provider`, `bloc` and `slang` are release candidates.
- Android renders on GLES. Vulkan on Android does not work through the Impeller C SDK yet.
- No external textures on the native hosts, as said above.
- I have phone measurements for Android only. The iOS host is checked in the simulator and by end-to-end tests, and device numbers are still to be taken.
- Desktop and browser stay on Avalonia. It is also the reference backend for pixel comparisons with Flutter.

## What I would tell myself at the start

- If the goal is parity, make every difference a row in a table, with a condition for closing it.
- Before removing a dependency, write the test that counts it. A number that may only go down did more for this refactor than any plan.
- A recorded picture should be data. Closures tie the whole framework to one renderer.
- Measure the prototype against written criteria, and expect the first number to be bad.
- For platform integration, port the code that already survived production.

The code is on [GitHub](https://github.com/Plumix-Net/Plumix), the docs and a widget catalog are at [plumix.net](https://plumix.net/), and a new app is two commands:

```bash
dotnet new install Plumix.Templates
dotnet new plumix-app -n HelloPlumix
```

If you have ported a framework between languages, I would like to hear which parts refused to translate.
