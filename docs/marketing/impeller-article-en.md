---
# English version of habr-impeller-article.md. Published 2026-12-31.
# dev.to: https://dev.to/egorozh/i-threw-dart-out-of-flutter-and-its-already-in-the-app-store-18lf
# Medium: https://medium.com/@egorozh.dev/i-threw-dart-out-of-flutter-and-its-already-in-the-app-store-fc7d78cff0ce
# Pictures: docs/assets/devto-2026-12-31/ (not in git), uploaded to each site by hand. Covers: cover-devto.png for dev.to, cover.png for Medium.
# Medium has no tables: the measurements become a list there, and the AI note goes right after the first paragraph. Canonical link on Medium points to dev.to.
title: "I threw Dart out of Flutter, and it's already in the App Store"
published: true
description: "Plumix is Flutter rewritten in C#. It now draws with Impeller on Android and iOS, has a stable release, and the first app built on it is live in both stores. With GIFs and numbers."
tags: dotnet, csharp, flutter, mobile
cover_image: ../assets/devto-2026-12-31/cover-devto.png
---

Hi! I'm Egor, a mobile developer, and I'm rewriting Flutter in C#. The project is called [Plumix](https://plumix.net). Widgets, `SetState`, layout, gestures and animations are the same as in Flutter, just without Dart.

Half a year ago it was more of an experiment. A lot has changed since then:

- on Android and iOS Plumix now draws with Impeller, like Flutter itself;
- the Material and Cupertino libraries are fully ported;
- there is a stable release;
- the first app built on Plumix is in the App Store and Google Play.

## Impeller

At first Plumix ran on top of Avalonia everywhere, phones included. The Avalonia team is adding Impeller to their framework, so my plan was to sit and wait until I got it for free. I didn't wait, and in November I plugged it in myself.

If you haven't heard of it: Impeller draws the interface on the GPU. Google wrote it for Flutter to replace Skia. Skia could compile shaders right in the middle of an animation, and the animation stuttered. Impeller compiles them ahead of time.

On phones Plumix doesn't use Avalonia anymore. It opens a regular Activity on Android and a regular ViewController on iOS and draws into them itself. I had to port text input, the keyboard and TalkBack and VoiceOver support from the Flutter engine. Calling Impeller from C# is possible thanks to NImpeller, a library by the Avalonia team. Huge thanks to them for it.

Here is what I measured in November on my Pixel 4a 5G. The app is the same, the only difference is what it draws with:

| | Avalonia + Skia | Impeller |
|---|---|---|
| APK size | 36.2 MB | 25.7 MB |
| Launch to first frame | 1,086 ms | 638 ms |
| Dropped frames per scroll run | 13–23 | 1–3 |

By the way, the first Impeller version started slower than the Avalonia one: 1,371 ms. Shaders are compiled at startup, which takes about 800 ms, and the main thread was blocked all that time. I moved rendering to its own thread, the way Flutter does it, and got 638.

The very first launch after install is still slower, 1.1–1.3 seconds, because the GPU driver hasn't saved the shaders to disk yet. I haven't measured any of this on an iPhone so far.

## Avalonia on desktop, Plumix on mobile

Plumix works on desktop too, with Avalonia opening the window for it. But I build my own apps differently.

I think a desktop app needs its own interface: tables, hotkeys, several panels, proper mouse support. Avalonia has all of that. A phone needs swipes, sheets and bouncy scrolling, and that's where Plumix comes in. So the app has one core and two interfaces:

![One shared core, Avalonia on desktop, Plumix on mobile](../assets/devto-2026-12-31/architecture.png)

Everything lives in one project. Each feature is split into layers, and the UI layer comes in two versions:

```
Features/TestRun/
├── Domain/          shared
├── Data/            shared
└── Presentation/
    ├── Desktop/     Avalonia, XAML + MVVM
    └── Mobile/      Plumix, widgets + Bloc
```

The `.csproj` picks the right half for each platform, so there is no `#if` in the code. Avalonia doesn't get into the mobile build at all.

The downside is obvious: you write the interface twice. But it's one language and one project, and you don't have to repeat the logic in Dart.

## How it feels on iOS

When I tried Avalonia on mobile, I missed the familiar scrolling, swipes and pull-to-refresh. In Plumix all of that came over from Flutter. For this article I put together a settings screen with the `Plumix.Cupertino` package and recorded it in the simulator.

Bouncy scrolling and pull-to-refresh:

![A settings screen with bouncy scrolling and pull-to-refresh](../assets/devto-2026-12-31/01-scroll-refresh.gif)

Swipe back, which you can change your mind about halfway, and a long-press menu:

![Swipe back and a context menu](../assets/devto-2026-12-31/02-back-menu.gif)

The time picker wheel:

![The time picker wheel](../assets/devto-2026-12-31/03-picker.gif)

It doesn't take much code. Here is a screen with bouncy scrolling, a large title and pull-to-refresh:

```csharp
public override Widget Build(BuildContext context) => new CupertinoPageScaffold(
    child: new CustomScrollView(slivers:
    [
        new CupertinoSliverNavigationBar(largeTitle: new Text("Settings")),
        new CupertinoSliverRefreshControl(onRefresh: LoadAsync),
        new SliverToBoxAdapter(child: CupertinoListSection.InsetGrouped(children:
        [
            CupertinoListTile.Notched(
                title: new Text("Airplane Mode"),
                trailing: new CupertinoSwitch(
                    _airplane,
                    on => SetState(() => _airplane = on))),
        ])),
    ]));
```

If you've written Flutter, there is nothing to explain here.

There is no Liquid Glass from iOS 26 yet. Flutter doesn't have it either, and Plumix follows Flutter one to one.

## NetBench: the first Plumix app in the stores

To try the framework on something real, I built [NetBench](https://plumix.net/netbench) with it. It's a load testing tool for APIs: you enter an address, the number of users and the time, and it shows requests per second, latency and errors. It's handy when you want to check production quickly and there is no laptop around.

![A NetBench run on iOS](../assets/devto-2026-12-31/04-netbench.gif)

NetBench is built exactly as described above: Plumix on the phone, Avalonia on desktop. It's free and open source:

- [App Store](https://apps.apple.com/app/id6826672326)
- [Google Play](https://play.google.com/store/apps/details?id=net.plumix.netbench)
- [Windows, macOS and Linux](https://github.com/Plumix-Net/NetBench/releases)
- [Source code](https://github.com/Plumix-Net/NetBench)

Without a real app I would never have found many of the bugs. For example, on Android the app crashed if your finger slid a little to the side while tapping the back arrow. The tests didn't catch it, it only came up in production.

## Releases and what's next

A Plumix version matches the Flutter version it follows:

- `3.47.0-preview.3`: I'm porting Flutter 3.47.0, not everything is ready;
- `3.47.0`: everything is ported;
- `3.47.0.5`: my own fixes on top.

Material and Cupertino have their own numbers, because in Flutter they now live in separate packages.

When a new Flutter comes out, I take the diff from the previous version, port it to C# and run the tests. There are more than 28 thousand of them, and many are Flutter's own tests, also rewritten in C#. Most of the porting is done by AI agents, and I review it. Breaking changes only happen when I move to a new upstream version.

The first stable version, 3.47.0, came out on December 23, and on December 30 I had already caught up with Flutter 3.50.4.

The plans:

- maps, WebView, video and camera inside the interface. They aren't there now, and it's the biggest gap;
- the next Flutter versions;
- stable versions of Provider, Bloc, Slang, in-app purchases and sign-in with Google and Apple. All of it is already ported, but still at the release candidate stage.

## Try it

You need .NET 11:

```bash
dotnet new install Plumix.Templates
dotnet new plumix-app -n HelloPlumix
cd HelloPlumix
dotnet run --project HelloPlumix.Desktop
```

The template comes with desktop, Android and iOS projects.

- Website: [plumix.net](https://plumix.net)
- GitHub: [Plumix-Net/Plumix](https://github.com/Plumix-Net/Plumix)

Stars and issues are very welcome. And tell me in the comments: if C# is your main language, what do you build mobile apps with now? MAUI, Avalonia, Uno, or did you leave for Flutter after all?

*AI helped me write and translate this article.*
