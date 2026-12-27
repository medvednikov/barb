# Barbarian for Windows

[Download Barbarian.zip](https://github.com/medvednikov/barb/releases/latest/download/Barbarian.zip) for 64-bit Windows 10 or 11. You need a Direct3D 11 graphics card.

1. Extract the whole ZIP to a folder you can write to.
2. Open **barbarian.exe** inside the Barbarian folder. Keep the data folder and both executables together.
3. Choose **New Game** or **Load Game**. Press Esc to pause, save or quit.

## Updates

On startup, the launcher checks a small version file on GitHub. When a newer release is available it compares SHA-256 hashes and downloads only new or changed files. Existing models, animations and sounds with matching contents stay in place. Let the update finish before closing the window.

If the connection fails, the launcher starts the installed game and retries next time. For offline play you can also open **game.exe** directly. To check for missing or damaged files, close the game, delete only **version.txt** and open **barbarian.exe** again.
