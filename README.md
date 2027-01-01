**🇬🇧 English** · [🇷🇺 Русский](https://github.com/Rom1ko315/Rom1ko315/blob/main/README.ru.md)

**I take ideas that interest me and, together with AI agents, turn them into things that work.**

I like tasks that sound simple when you say them and turn out to be far from simple when you do them. The projects here are different from one another, each hard in its own way, and that variety is what I enjoy. They still touch at the edges, and in time they will come together as one ecosystem.

I do not add complexity for its own sake. It grows by itself: out of the task, out of what I learn along the way, and out of what I want the result to be. A project for the sake of a project does not interest me. What does is finding the limit of what I can do, pushing it further and reaching a new level myself.

I work as a team: me and three leading AIs, Claude, GPT and Gemini. To me they are partners, not tools. Each of us has weak spots, and working together we cover them for one another. My part is the idea, the direction and the bar of quality, checking the result live, and every decision. It makes a very good team.

### Laptop repair

- **[viberepair-public](https://github.com/Rom1ko315/viberepair-public)**: working notes of a repairer and an AI agent. Twenty real repairs with what worked and what we never found out, one of them told hour by hour, and the agent's mistakes with the price of each. Among them are a flooded Dell XPS 13 that was already written off as a donor, and a 50-ball BGA on a 0.4 mm pitch reballed by hand without a stencil. There is also a kit with which your own agent sets up the same workshop.
- **[ite-ec-emulator](https://github.com/Rom1ko315/ite-ec-emulator)**: runs the real firmware of a laptop's embedded controller on an ordinary PC, to find out what the board is waiting for when it does not start. Pure Python with no dependencies, written for three ASUS models. Checked on a real board with a logic analyser: the first 15 exchanges with the charger matched the prediction byte for byte. Inside there is also PROGAR, our own shooter computed on a real laptop by the chip that reads the keyboard.
- **[interactive-laptop-board-simulator](https://github.com/Rom1ko315/interactive-laptop-board-simulator)**: an ASUS X415EA board in a web page, with the original controller firmware running inside instruction by instruction. Cut a trace, short a rail, drain the battery, put a multimeter on any signal, and the laptop stalls where a real one would. Checked against three recordings from a real board: 14,096 of 14,098 lines repeat. [Open it in the browser »](https://rom1ko315.github.io/interactive-laptop-board-simulator/) You will need a BIOS file from the manufacturer's website.
- **[lenovo-ec-unlocker](https://github.com/Rom1ko315/lenovo-ec-unlocker)**: removes the ThinkPad supervisor password from a dump of the embedded controller. It needs physical access and a hardware programmer, and it does not touch disk encryption. For lawful repair only.
- **[laptop-xray-test](https://github.com/Rom1ko315/laptop-xray-test)**: a check of a used laptop from a USB stick, before buying or resale. It reads the hardware, finds the surprises that usually show up after the purchase (BIOS passwords, remote-lock agents, battery and SSD wear), walks you through hands-on tests and prints a report with a QR code. Works offline.

### Windows utilities

- **[DellGpuPowerFix](https://github.com/Rom1ko315/DellGpuPowerFix)**: returns full power to an NVIDIA GPU on Dell laptops when its limit gets stuck at 30 W instead of, say, 115 W and everything runs three to four times slower. One small exe, no installer.
- **[logi-battery](https://github.com/Rom1ko315/logi-battery)**: a tray widget that shows the battery level of Logitech devices and reminds you to charge them. One exe, works without G HUB or Logi Options+.

### For fun

- **[zhelezo-os](https://github.com/Rom1ko315/zhelezo-os)**: IronOS, a retro operating system that lives in the browser: a power button, POST, BIOS Setup, a desktop with windows and 27 programs. Inside is almost a universe of its own: five websites in a built-in browser with a forum of 21 characters, an 8-bit console with cartridges, a PC repair bench, four quests and 69 achievements, some of them secret. And Server-tan, a tamagotchi that used to feel a real server. While the project lived on that server, it also had multiplayer that nobody noticed: all the guests shared one Server-tan, one guestbook and one hall of fame, and saw each other's cursors live. The showcase on GitHub plays that part right in your browser. No dependencies and no image or sound files: the interface is drawn in code and the sound is synthesized. [Power it on »](https://rom1ko315.github.io/zhelezo-os/en/)

### Now

- Laptops keep arriving. Finished repairs go into `viberepair-public`.
- Most of the work these days happens in projects that are not public yet. A few words about them are below. I plan to update this page more often.

### What's coming

Not public yet. No dates; the details stay for the releases.

- **Subtitle Tutor** (a working title, I will change it at release): a Chrome extension and a server on your own computer for learning English from what you watch anyway: subtitles, translation and a word card over YouTube, Twitch and many other sites. Speech recognition, translation and the voice run locally, and nothing is sent anywhere. The main features already work. A launcher and checks on other people's computers are left before the first public release. Most likely it will be ready in the next couple of weeks.
- **IronOS, a big update**: you will be able to move your world to another device without a server and without an account. Probably out in the next couple of weeks.
- **ytdb**: a knowledge base built from the videos, articles and guides of experienced masters in game development, 3D and animation, so that an AI agent leans on their experience and not on its own guesses. It started from the idea of an LLM wiki. Nothing is taken on trust: every fact has its address, down to the minute and the second, a script checks the quotes, other agents re-check the meaning blind, and every check has to be able to fail. That makes the project painstaking and, frankly, tedious: the checking is so strict that I almost need a pass to get into my own project. A public version will come later.
- **Horo** (an internal working title, I will change it later): a 3D character that lives on top of the Windows desktop: walks, sits, dances to music and reacts to what is happening on the computer. It is meant to be someone who remembers and knows you, behaves ethically, does not get on your nerves and does not grow boring with time. Electron and three.js; it works locally for most tasks. The first version became a good prototype within a few days, back in the autumn of 2026, right after I installed Claude Code. Then I saw that I was running into my own limits more than into the AI agent's, so the new one is being built from scratch, to the bar of quality I set for myself. The idea is larger than a desktop character and assistant. It is my main project: taken as a whole idea, everything else on this page is just side quests to grow up to it.
