# Installation

## 1. Download

Get the ZIP for your system from the
[Releases page](https://github.com/CreativeDiscoveryDE/re-max/releases), unpack it anywhere and
start

- **Windows:** `re-max.exe`
- **Linux:** `re-max.x86_64`

No installer, no admin rights. The game keeps its settings and save games in your user folder.

## 2. Your own copy of M.A.X.

re-m.a.x contains **no files from the original game**. You need your own copy of M.A.X.:

| Source | Speech |
|---|---|
| Steam (Windows or Linux) | English |
| GOG (Windows or Linux) | English |
| Original CD | German, English, French, Italian |
| Any folder with `MAX.RES` | whatever is in it |

## 3. First start

On the first start a setup dialog searches the usual places – Steam and GOG folders, CD drives,
on Windows also the registry – and lists every installation it finds. Pick one (or choose a
folder yourself) and the game reads the graphics, sounds, music, maps and films from it and stores
them in a single file in your user folder. This takes a moment and happens only once; nothing is
downloaded.

With a CD you can take it out afterwards – re-m.a.x does not need it any more.

To run the setup again later, start the game with `-- --original-setup`.

## Where are my files?

| | Windows | Linux |
|---|---|---|
| Settings, saves, prepared originals | `%APPDATA%\Godot\app_userdata\ReM.A.X` | `~/.local/share/godot/app_userdata/ReM.A.X` |
| Screenshots (F12) | `…\ReM.A.X\screenshots` | `…/ReM.A.X/screenshots` |
