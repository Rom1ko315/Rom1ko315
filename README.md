<div align="center">

**🇬🇧 English** · [🇷🇺 Русский](https://github.com/Rom1ko315/Rom1ko315/blob/main/README.ru.md)

<p><img src="assets/banner-en.svg" width="100%" alt="I take the ideas that hook me and, together with AI agents, turn them into things that work. Cables already run between them."></p>

</div>

<p><img src="assets/map-en.svg" width="100%" alt="A map of the projects drawn as an IronOS desktop: the windows Bench, Silicon, Screen and Next, with cables between them."></p>

<code>&gt; Click a section to open it</code>

<details>
<summary><h3><code>[1] HARDWARE EXPERIMENTS</code></h3> <kbd>viberepair-public</kbd> <kbd>ite-ec-emulator</kbd> <kbd>interactive-laptop-board-simulator</kbd></summary>

- **[viberepair-public](https://github.com/Rom1ko315/viberepair-public)**: working notes of a repairer and an AI agent. Twenty-one real repairs with what worked and what we never found out, one of them told hour by hour, and the agent's mistakes with the price of each. Among them are a flooded Dell XPS 13 that was already written off as a donor, and a 50-ball BGA on a 0.4 mm pitch reballed by hand without a stencil. There is also a kit with which your own agent sets up the same workshop.
- **[ite-ec-emulator](https://github.com/Rom1ko315/ite-ec-emulator)**: runs the real firmware of a laptop's embedded controller on an ordinary PC, to find out what the board is waiting for when it does not start. Pure Python with no dependencies, written for three ASUS models. Checked on a real board with a logic analyser: the first 15 exchanges with the charger matched the prediction byte for byte. Inside there is also PROGAR, our own shooter computed on a real laptop by the chip that reads the keyboard. It has since grown into **Micro Claude OS** — a menu, that shooter, a wire game and a Dhrystone benchmark in the empty tail of the controller's firmware; the benchmark puts that keyboard chip near a 386, and the laptop goes on working as usual.
- **[interactive-laptop-board-simulator](https://github.com/Rom1ko315/interactive-laptop-board-simulator)**: an ASUS X415EA board in a web page, with the original controller firmware running inside instruction by instruction. Cut a trace, short a rail, drain the battery, put a multimeter on any signal, and the laptop stalls where a real one would. Checked against three recordings from a real board: 14,096 of 14,098 lines repeat. [Open it in the browser »](https://rom1ko315.github.io/interactive-laptop-board-simulator/) You will need a BIOS file from the manufacturer's website.

</details>

<details>
<summary><h3><code>[2] FOR FUN</code></h3> <kbd>zhelezo-os</kbd></summary>

- **[zhelezo-os](https://github.com/Rom1ko315/zhelezo-os)**: IronOS, a retro operating system that lives in the browser: a power button, POST, BIOS Setup, a desktop with windows and 40 programs. Inside is almost a universe of its own: six websites in a built-in browser with a forum of 24 characters, an 8-bit console with cartridges, a 3D bench where you repair and build PCs, a shop where you sell them, an auction, a 2005 messenger, four quests and 69 achievements, some of them secret. And Server-tan, a tamagotchi that used to feel a real server, with new company since version 2.0: Ossie, who is the OS herself and lives on your windows, and Calculator-tan, who would rather not do your sums. Your progress fits on a picture of a floppy disk, and you can carry it to another device without a server or an account. Since version 2.1 the terminal is for real: files and pipes, a working `apt` with 48 programs, and git that loads a public GitHub repository and lets you take your commits home. In 2.2 Server-tan brought her own laptop: a 3D one you can take apart and repair, with PROGAR and WIRE from [ite-ec-emulator](https://github.com/Rom1ko315/ite-ec-emulator) running on its screen as real machine code. In 2.3 laptops arrived at the repair bench, and their repairs are not made up: the course, the numbers and the causes come from [viberepair-public](https://github.com/Rom1ko315/viberepair-public), and the in-game X-ray grew out of [laptop-xray-test](https://github.com/Rom1ko315/laptop-xray-test). While the project lived on that server, it also had multiplayer that nobody noticed: all the guests shared one Server-tan, one guestbook and one hall of fame, and saw each other's cursors live. The showcase on GitHub plays that part right in your browser. No dependencies and no image or sound files: the interface is drawn in code and the sound is synthesized. [Power it on »](https://rom1ko315.github.io/zhelezo-os/en/) · [Which model did what »](https://rom1ko315.github.io/zhelezo-os/en/stats.html)

</details>

<details>
<summary><h3><code>[3] SMALL THINGS</code></h3> <kbd>lenovo-ec-unlocker</kbd> <kbd>laptop-xray-test</kbd> <kbd>DellGpuPowerFix</kbd> <kbd>logi-battery</kbd></summary>

- **[lenovo-ec-unlocker](https://github.com/Rom1ko315/lenovo-ec-unlocker)**: removes the ThinkPad supervisor password from a dump of the embedded controller. For lawful repair only.
- **[laptop-xray-test](https://github.com/Rom1ko315/laptop-xray-test)**: a check of a used laptop from a USB stick before buying, with a printable report.
- **[DellGpuPowerFix](https://github.com/Rom1ko315/DellGpuPowerFix)**: gives an NVIDIA GPU on Dell laptops its full power back when the limit gets stuck at 30 W.
- **[logi-battery](https://github.com/Rom1ko315/logi-battery)**: a tray widget with the battery level of Logitech devices.

</details>

<details>
<summary><h3><code>[4] NOW</code></h3></summary>

- A keyboard controller now runs **Micro Claude OS** — a tiny system with a shooter and a Dhrystone benchmark (386-class), in the empty tail of its firmware, while the laptop stays normal. [The demo »](https://github.com/Rom1ko315/ite-ec-emulator/blob/main/demo/README.md)
- IronOS 2.3 “Not Made Up” is out: real repairs on the bench. [What's new »](https://github.com/Rom1ko315/zhelezo-os#whats-new-in-23)
- Finished repairs will go into `viberepair-public`.
- Most of the work these days happens in projects that are not public yet. A few words about them are below. I plan to update this page more often.

</details>

<details>
<summary><h3><code>[5] WHAT'S COMING</code></h3> <kbd>Subtitle Tutor</kbd> <kbd>ytdb</kbd> <kbd>Horo</kbd></summary>

Not public yet. No dates; the details stay for the releases.

- **Subtitle Tutor** (a working title, I will change it at release): a Chrome extension and a server on your own computer for learning English from what you watch anyway: subtitles, translation and a word card over YouTube, Twitch and many other sites. Speech recognition, translation and the voice run locally, and nothing is sent anywhere. The main features already work. A launcher and checks on other people's computers are left before the first public release. Most likely it will be ready in the next couple of weeks.
- **ytdb** (an internal working title, I will change it later): a knowledge base built from the videos, articles and guides of experienced masters in game development, 3D and animation, so that an AI agent leans on their experience and not on its own guesses. It started from the idea of an LLM wiki. Nothing is taken on trust: every fact has its address, down to the minute and the second, a script checks the quotes, other agents re-check the meaning blind, and every check has to be able to fail. That makes the project painstaking and, frankly, tedious: the checking is so strict that I almost need a pass to get into my own project. A public version will come later.
- **Horo** (an internal working title, I will change it later): a 3D character that lives on top of the Windows desktop: walks, sits, dances to music and reacts to what is happening on the computer. It is meant to be someone who remembers and knows you, behaves ethically, does not get on your nerves and does not grow boring with time. Electron and three.js; it works locally for most tasks. The first version became a good prototype within a few days, back in the autumn of 2026, right after I installed Claude Code. Then I saw that I was running into my own limits more than into the AI agent's, so the new one is being built from scratch, to the bar of quality I set for myself. The idea is larger than a desktop character and assistant. It is my main project: taken as a whole idea, everything else on this page is just side quests to grow up to it.

</details>
