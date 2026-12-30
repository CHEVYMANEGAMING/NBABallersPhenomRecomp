# NBA Ballers: Phenom Recomp

A fan-made Windows port of **NBA Ballers: Phenom** (original Xbox, 2006), with HD uniforms, new faces, new players and a real 3D crowd.

It isn't an emulator. The app takes **your own copy of the game** and rebuilds it on your PC as a normal Windows program.

**[Download the latest version](https://github.com/Chevymanegaming/NBABallersPhenomRecomp/releases)**

![Anthony Edwards against Michael Jordan '85 in front of the 3D crowd](pictures/crowd_1on1.jpg)
*Anthony Edwards against Michael Jordan '85, with the new 3D crowd behind them.*

> **You need your own copy of the game.** The game itself is not included here, so please don't ask for it or share links to it.

## What's new

**New players**

| Player | Uniform | Notes |
| --- | --- | --- |
| Anthony Edwards | Timberwolves #5 | Home white and away blue, own 3D head, announcer calls him |
| Michael Jordan '96 | Bulls #23 | Bald, with his own 3D head |
| Michael Jordan '85 | Bulls #23 | With hair, classic jersey and short shorts |
| Charles Barkley '93 | Suns #34 | Purple and white uniforms, own 3D head |
| Kyrie Irving | Mavericks #11 | Playable, but his face is still a placeholder |
| Tray | Black jacket and camo shorts | The streamer, under **Personalities**. Own 3D head and outfit, moving mouth and eyes, announcer says his name |

Kyrie, both Jordans, Barkley and Tray use player slots that were hidden on the disc. Anthony Edwards takes Latrell Sprewell's place. You can switch each new player off in the launcher, and the original roster comes back.

| Anthony Edwards | Michael Jordan '96 |
| --- | --- |
| ![Anthony Edwards](pictures/face_edwards.jpg) | ![Michael Jordan '96](pictures/face_jordan96.jpg) |
| **Michael Jordan '85** | **Charles Barkley '93** |
| ![Michael Jordan '85](pictures/face_jordan85.jpg) | ![Charles Barkley '93](pictures/face_barkley.jpg) |

![Tray on the player select screen](pictures/face_tray.png)
*Tray on the player select screen, under Personalities.*

**New faces**

- LeBron James has a new 3D head, made to look like his 2005-06 season.
- Kobe Bryant, Shaquille O'Neal, Carmelo Anthony, Lamar Odom and Allen Iverson have faces repainted 8 times as sharp as the disc's.
- Skin color matches from head to toe on every player.

| LeBron James | Kobe Bryant |
| --- | --- |
| ![LeBron James](pictures/face_james.jpg) | ![Kobe Bryant](pictures/face_bryant.jpg) |
| **Allen Iverson** | **Carmelo Anthony** |
| ![Allen Iverson](pictures/face_iverson.jpg) | ![Carmelo Anthony](pictures/face_anthony.jpg) |
| **Shaquille O'Neal** | **Lamar Odom** |
| ![Shaquille O'Neal](pictures/face_oneal.jpg) | ![Lamar Odom](pictures/face_odom.jpg) |

**3D crowd**

- The flat cardboard people around 30 courts are now moving 3D fans, up to 38 more on each court.
- Every one of those 3D fans has 4,000 triangles (the disc's fans have about 180), with real fingers and rounder bodies.
- The people who pass you the ball got real hands and better bodies too.
- Fans who sit or stand far away are still flat.

![Fans before and after](pictures/preview_fans.jpg)
*Preview of the models, not a game screenshot.*

**Picture and speed**

- HD uniforms, names and numbers for every team
- Courts, menus and loading screens up to 4 times as sharp, in the original colors
- 16:9, 16:10 and 21:9 widescreen, up to 6x resolution
- Runs with 128 MB of game memory instead of the Xbox's 64 MB

**Launcher**

- One .exe with settings, controls and mods in one place, and no command prompts
- Xbox controllers and keyboard, with keys you can change
- Workshop: put your own pictures on jerseys, faces and courts, and pick headbands, sleeves and pads for each player
- Share your players: export a player or your whole Workshop as a .zip, install someone else's, and undo the last import
- Press **F10** in the game for settings and the roster editor

**Roster editor in the game (F10)**

Change a player's number, body size, category, headband, wristbands, rubber bands and more, and see it on him right away.

| Charles Barkley '93 | Michael Jordan '96 |
| --- | --- |
| ![Editing Charles Barkley](pictures/editor_barkley.jpg) | ![Editing Michael Jordan '96](pictures/editor_jordan96.jpg) |

## More screenshots

| | |
| --- | --- |
| ![Anthony Edwards on the court](pictures/edwards_court.jpg) | ![Anthony Edwards going up for a dunk](pictures/game_dunk.jpg) |
| ![2-on-2 at night](pictures/game_2on2.jpg) | ![Carmelo Anthony on the attack](pictures/game_2on2_b.jpg) |
| ![Kobe Bryant and Carmelo Anthony](pictures/bryant_court.jpg) | ![Michael Jordan '85 in the roster editor](pictures/editor_jordan85.jpg) |

## What you need

- Windows 10 or 11, 64-bit
- A graphics card that supports DirectX 11
- About 15 GB of free space for setup, plus 1.5 GB for the remastered courts and menus
- An internet connection the first time, to download the free tools that build the port
- Your own **USA Xbox** copy of NBA Ballers: Phenom, as a disc image (.iso, .xiso, .7z or .zip). The PS2 version and other regions won't work.

You don't need to install Python or anything else. It's all inside the launcher.

## How to install

1. Go to the **Releases** page and, under **Assets**, download the file that ends in **windows-x64.exe**, such as `NBABallersPhenomRecomp-v2.1.3-beta-windows-x64.exe`. You don't need the "Source code" files.
2. Open it. There's nothing to extract. Windows may warn you that it doesn't know the app, since it isn't signed. The first start takes a moment while it unpacks.
3. Choose your disc image and let the launcher build the port. This takes a while, but it only happens once.
4. Press **Play**. The first start takes a few extra minutes while your PC makes the HD pictures.

The port is kept in `%LOCALAPPDATA%\BallersPhenom`, so make sure the drive Windows is on has enough free space.

## How to update

1. Close the game and the launcher.
2. Download the newest file that ends in **windows-x64.exe** from the **Releases** page.
3. Open it. It updates itself and keeps your game, saves, settings and edited players. After that you can delete the old .exe.
4. If it shows **Update the port**, press it.

## Known problems

- This is a beta, so expect some bugs.
- Kyrie Irving still has a placeholder face.
- In widescreen, the scores and names stay in the middle of the screen.
- In widescreen, the title screen shows uneven edges, and other menus may look off here and there.
- It has only been tested on one PC so far, a laptop with an RTX 3050. If it runs slowly, lower **Graphics quality** or turn off **3D crowd**.

## Something went wrong?

Open an **Issue** and tell me:

- what you were doing (mode, court and players)
- your graphics card
- the version number at the top of the launcher

Add a screenshot if you can. The play log helps a lot too: in the launcher, go to **Help**, then **Open the play log**. Please don't attach any game files.

## Credits

- **[xboxrecomp](https://github.com/apexJCL/xboxrecomp)**, the open-source toolkit that makes this port possible (MIT, with some LGPL parts)
- **[llvm-mingw](https://github.com/mstorsjo/llvm-mingw)**, the compiler that builds it
- **Anton** and **Roboto**, the free fonts used for new numbers and names (SIL Open Font License)
- **Python**, included in the launcher (PSF License)
- **Midway**, who made the original game
- Code and artwork made with help from Claude, an AI by Anthropic

## Legal

This is a free, unofficial fan project. It isn't made, approved or supported by the NBA, its teams or players, Midway, Microsoft or anyone who owns rights to the game. All names, logos and trademarks belong to their owners. Please support the original by using a copy you own.
