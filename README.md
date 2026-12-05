# Erudite v1.1

A free AI helper for **Roblox Studio** on **Windows 11** and **Windows 10**. It reads and edits your open game (scripts, parts, GUIs), tests ideas, and can attack your own game to find exploit holes. It works with any game.

Made by **Eggmaster** (@husamnoob).

Erudite runs on Google's free Gemini model (`gemini-3.5-flash-lite`), so it is fast and costs nothing, but a free model is not as strong as the paid ones. Always playtest your game and look over Erudite's changes before you publish. Use `/rollback` if something is wrong.

## What you need

- Windows 11, or Windows 10 (not tested on Windows 10 yet)
- Roblox Studio (latest version)
- [Node.js](https://nodejs.org)
- The free command-line tool that Erudite is built on. Open PowerShell and run: `irm https://claude.ai/install.ps1 | iex` (this is the official installer from its website)
- [Git for Windows](https://git-scm.com/downloads/win) (recommended: the tool can use it to run commands more reliably)
- A free Gemini key from https://aistudio.google.com/apikey
- Windows Terminal, free from the Microsoft Store (usually already on Windows 11, but not on Windows 10)

## Set up

1. Download the zip. Right-click it, choose **Properties**, tick **Unblock**, press OK, then unzip it.
2. In Roblox Studio, open **Assistant**, click the **...** menu, then **Manage MCP Servers**, and turn on **Enable Studio as MCP server**.
3. Open your game in Studio.
4. Double-click `Erudite.cmd`.
5. The first time, Erudite shows you how to save your Gemini key. Follow the steps in the second window, close every Erudite window, then start Erudite again.

Never share your key with anyone or paste it into a chat.

## Commands

| Command | What it does |
|---|---|
| `/cards` | Opens the CARDS folder and lists your cards |
| `/cardadd` | Adds a card to your game. Type a note after `//` |
| `/exploit` | Attacks your own game, ranks the holes, then fixes them |
| `/huhgame` | Scrambles your game's client code so it is harder to read (backs up first) |
| `/rollback` | Undoes the last change Erudite made |
| `/stud-ui` | Builds bright cartoon "stud style" menus (shops, buttons, money counters) |

## Lessons

When you tell Erudite it was wrong, or it uses a tool that does not exist, it must save a lesson in `lessons.json` before it can finish. It reads all lessons every time it starts. You can read or edit that file.

## Good to know

- Studio must be open with a game loaded, or Erudite says it cannot find Studio.
- Erudite can read and change your open game. Only use it on games you own, and keep a backup.
- If Windows blocks a file, unblock the zip first (step 1).
- The card-maker-prompt.txt is a prompt for other AIs to make cards.

## Extra Note

i am making a new cli for erudite instead of claude code so v1.2 might take a while it'll be a cool cli for now its pancake cli which will have a seperate repo  then,
i will merge it into erudite to make a erudite cli! here is a sneak peak
<img width="1098" height="390" alt="image" src="https://github.com/user-attachments/assets/de8aa7f9-cdf4-4ef1-babe-1b772f3481b5" />


## License

Free for noncommercial use. You may use, change and share Erudite for noncommercial purposes, as long as you keep the notice that credits **Eggmaster** (@husamnoob) as the original creator. You may not sell it or use it commercially. Full terms are in `LICENSE`. Other people's work included here keeps its own license: see `THIRD-PARTY-LICENSES.md`.
