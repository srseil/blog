---
date: "December 2026"
title: "Ten Years of Cubicolor"
subtitle: "Rewriting a Puzzle Game Against Nothing but the Operating System"
description: "How a 2016 puzzle game went from Java and libGDX to Godot to a C# rewrite that talks to Metal, Direct3D and Vulkan directly, without breaking a single save."
image: "https://srseil.com/articles/ten-years-of-cubicolor/normal-03-2016-2026.png"
---

In March 2016 I released [Cubicolor](https://store.steampowered.com/app/454190/Cubicolor/?utm_source=blog&utm_medium=article&utm_campaign=rewrite-article) on Steam, a small puzzle game about a cube that rolls across a board of colored tiles. The rules fit in one sentence: pick up the colors the board asks for and reach the exit, all on one single path. There are 48 levels, a piano soundtrack, and not much else.

![Cubicolor 2.0, the twelfth level of the Genius difficulty](genius-12.png)

This December, version 2.0 went out. It is the third implementation of the same game. The levels are the same, byte for byte, and so is everything a player would recognize. Underneath, nothing is left: the game is now written in C# and talks directly to Metal on macOS, Direct3D 11 on Windows and Vulkan on Linux, with no engine, no framework and no third-party libraries. The only native library it ships is Steam's own.

I've long wanted to build software that can be handed off as done, and I think the way there is to depend on as little as possible, and only on stable interfaces. Cubicolor turned out to be the test case. This article is about why the game needed rewriting at all, what it looks like now, and what I'd tell myself in 2016.

# 2016: Java and libGDX

The first version was written in Java with [libGDX](https://libgdx.com/), which was a very reasonable choice at the time: one codebase for Windows, macOS and Linux (and, in theory, Android and the web), OpenGL underneath, and a friendly community. Steam builds shipped with a Java runtime bundled in, so players didn't have to install one.

Ten years later, that bundled runtime was the problem. It was a 2016 JRE built for Intel Macs, and the game stored its saves and settings in its own install directory, which modern operating systems increasingly don't like. Mac and Linux players were still getting exactly this build until this December.

# 2018: Godot

In 2018 I ported the game to [Godot](https://godotengine.org/) 3. The idea was to stop maintaining my own little engine and let a real one take care of the platforms. The Godot version only ever went out for Windows, so from then on Windows players had one game and Mac and Linux players another.

When I went back to the Godot version this autumn to use it as the reference for the rewrite, I found a bug I had shipped eight years earlier: **the settings were never saved.** Godot wrote them to a `project.godot` file in the working directory, but at startup it only read the copy packed into the game. Every Windows player's settings reset on every launch, and their last choices had been sitting unread in the install folder ever since.[^godot]

I don't blame libGDX or Godot for any of this, both did what they promised. The problem was the same in both versions: almost everything between my code and the player's computer was someone else's code. I had frozen it at whatever version was current when I shipped, and from then on it only got older, while the operating systems around it kept changing.

[^godot]: This was a quirk of how Godot 3 handles project settings in an exported game, and my mistake for relying on it. The new version reads those orphaned files once, as the best available guess of what each player wanted.

# 2026: Nothing but the operating system

For the third version I went the other way: instead of picking a layer that hides the platforms, the game talks to each platform's own APIs.

| | macOS | Windows | Linux |
|---|---|---|---|
| Window and input | AppKit | Win32 | X11 |
| Graphics | Metal | Direct3D 11 | Vulkan |
| Audio | Core Audio | WASAPI | ALSA |
| Controllers | GameController | XInput | evdev |
| Text | Core Text | DirectWrite | FreeType and HarfBuzz |

Everything is called from C# through P/Invoke, compiled ahead of time with .NET's NativeAOT into a single executable per platform. On Linux that means calling a handful of system libraries that every desktop distribution ships, on macOS and Windows only what comes with the operating system.

That sounds like a lot of work, and it is more code than using an engine: about 16,000 lines in total, half of it the three platform layers and renderers. But each piece turned out to be smaller than I expected, because the game itself asks for so little: one orthographic camera, one light, alpha fades, some text. Each renderer is around a thousand lines, Vulkan's about two thousand, because Vulkan makes you spell out everything.

## Generating instead of loading

What made the dependency-free approach practical was taking the art style seriously: almost everything in Cubicolor is simple enough to generate in code.

![The third level of Normal in the 2016 version (left) and in 2.0 (right), where every shape is generated in code](normal-03-2016-2026.png)

- **The cube and the tiles** used to be meshes exported from Blender. They are now rounded boxes generated at startup, with smooth normals that also fixed some visible triangle seams in the old models.
- **The tile symbols** were 1536-pixel textures. They are now signed distance fields in the shader, sharp at any resolution.
- **The coloring effect,** where paint creeps up the cube's sides and closes over the top, used to be 30 animation frames of 2048×2048 masks. It is now a single shader that computes each point's distance from the cube's bottom edge and compares it with time. It looks the same, only smoother.
- **The sound effects** are synthesized when the game starts, in a few milliseconds. This also fixed something I hadn't noticed in 2016: two of the recordings the original sounds were edited from now carry licenses that require attribution, one of them for non-commercial use only.
- **The music** is the one thing that couldn't be generated: Kevin MacLeod's *Relaxing Piano Music*, 25 minutes of it. To avoid pulling in a library just to play it, the game has its own Ogg Vorbis decoder, written from the specification. It decodes the whole track about 300 times faster than it plays, which is good enough in my book.

![The coloring effect is now a shader: paint creeping up the cube as it rolls onto a red tile](coloring.png)

The result is that the game has no asset pipeline at all besides the levels, the fonts and the music. As a side effect, the store images and screenshots are rendered by the game itself, at whatever size Steam asks for.

The downloads also got smaller. The Godot build for Windows was about 225 MB, the new one is 34 MB and most of that is the music. The macOS version went from 82 MB to 41 MB, and that is a universal app with both Apple silicon and Intel code in it.

## Three renderers, one game

The obvious objection is that three platform layers means three times the bugs. In practice, the part that differs between platforms is narrow: each layer implements the same few interfaces (window, input, renderer, audio output, glyph rasterizer), and everything above them is shared. The rules of the puzzle are a separate project that cannot see the platform at all.

The bigger risk is the three shader languages (Metal Shading Language, HLSL and GLSL), which have to be kept in step by hand. For a game with two shaders that's fine. For a bigger game I'd think about sharing more of the shader code among the different backends.

# Not losing a single save

The one requirement I set for the rewrite was that no player loses their progress. That was more involved than it sounds, because there were two old save formats in four places:

- The Java version kept an XML file in the install directory.
- The Godot version kept three bytes in Godot's user data folder, one per difficulty.
- A Windows player from 2016 might have both, since the Godot version never migrated the Java saves.

The new version reads all of them on every start and takes, for each difficulty, the furthest progress found anywhere. Since progress only ever grows, merging is always safe. The old files are never changed or deleted, so a player can still switch back to the old version on a Steam beta branch. Settings are imported once, including the Godot settings that were never read.

There was one more trap: as far as I know, when an update no longer contains a file that the old version shipped, Steam removes it from the player's disk. The Java version had shipped a default empty save file, which players' real saves had overwritten in place. A careless update could have deleted every Mac and Linux player's progress before the new game ever got to read it. The new builds keep those files in place, and Steam is told never to touch them.

All of this was tested the only way that really counts: on real Steam installs, on all three systems, by installing the old public build, playing a few levels, switching to the new build on a beta branch, checking that the progress was there, and switching back.

# Testing without looking

Most of the checking was done without opening a window. The game can run headless: it renders into an offscreen image and takes commands from a script (`click "Play"`, `moves LBLFLBL`, `screenshot done.png`). A test plays the entire game, all 48 levels from the first start through every menu and setting to Quit, and fails on any warning. It runs in about two minutes on each platform.

A solver searches every level and proves that each one is still solvable, and the recorded solutions are replayed on every build. For levels I designed ten years ago, it was reassuring to have that proof.

The things a script can't judge (how it feels with a controller, whether fullscreen behaves on two monitors, whether the synthesized sounds are close enough) I checked by hand.

# How it was built

The rewrite was built with Claude Code: Claude wrote the code, I decided what to build, set the constraints, and checked the results.

I want to be plain about this, because it is the only reason version 2.0 exists at all. I have a day job, and the free time I have for games goes to new ones. Porting a ten-year-old puzzle game to three graphics APIs, writing an audio decoder and digging through two old save formats is not something I would ever have found the time for. With Claude Code, it took about a dozen evenings across six weeks of my free time, from the first plan in late October to the release in early December.

It wasn't a matter of typing one prompt and waiting. The work followed a written plan that we revised as things came up, and every decision along the way (Ogg Vorbis over a simpler format, hand-written GLSL over cross-compiled HLSL, which glibc version to require) was made, and written down, as we went. Some things only a human could judge: whether the synthesized sounds were close enough to the originals, how the game felt with a controller, whether it behaved properly on two monitors. And the save migration was tested on real Steam installs on my own machines.

What made it work, I think, is the headless mode described above. An agent can't look at a window, but it can run a script, read a log and look at a screenshot. Once the game could be played, checked and photographed entirely from the command line, Claude could verify its own work on all three platforms, and I could spend my time on the parts that needed me.

# Is it finished now?

The best bet for longevity, I think, is to code against a stable interface maintained by someone with a vested interest in keeping it alive. The operating systems' own APIs are the most stable interfaces a desktop program can depend on: Win32 still runs programs from the nineties, and Apple and the Linux desktops have kept AppKit, X11 and ALSA working for decades, if not always gracefully.

That is not a guarantee. Apple dropped 32-bit apps and OpenGL is on its way out there, X11 will eventually give way to Wayland, Direct3D 11 will one day be old the way Direct3D 9 is now. But each of these is one layer, in one folder of the code, and replacing one is a contained piece of work rather than a port of the whole game. That's the real difference from 2016: not that nothing will ever need to change again, but that when it does, I'll know exactly where.

Cubicolor 2.0 is [on Steam](https://store.steampowered.com/app/454190/Cubicolor/?utm_source=blog&utm_medium=article&utm_campaign=rewrite-article) for Windows, macOS and Linux. If you played it ten years ago, your progress should still be there. If it isn't, I'd really like to know.
