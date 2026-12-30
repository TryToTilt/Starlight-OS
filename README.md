# Starlight OS

![The welcome page](pictures/welcome.jpg)

**This is an early version (0.1.0).** So far it has run on one PC. If something does not work for you, please open an issue.

**Download:** `StarlightOS-0.1.0.zip` from the newest release. Windows 10 or 11, 64-bit.

Starlight OS keeps the films of your cinema at home: it knows what you have, finds what you ask for, fetches it into your own folder, and plans the evening. It works together with the Starlight theater, and it works alone.

It is free for personal use ([LICENSE.txt](LICENSE.txt)). It comes without films and without any provider or indexer; you choose what you connect. Fetch only what you have the right to.

## Start
1. Unpack the folder anywhere, for example beside your other programs. Not into a folder with films.
2. Double-click `StarlightOS.exe`. Windows will probably say "Windows protected your PC", because this is a free hobby project without a paid certificate. Choose **More info**, then **Run anyway**. A window opens; there is nothing to install and no account to make.
3. The first page leads you through what is needed:
   - **A key of the film database (TMDB).** Free, from the settings of an account at themoviedb.org.
   - **A folder for films** on one of your drives. Films that lie in it already are found by their names, best as `Title (Year)`.
   - **A Usenet provider**, as many as you like.
   - **An indexer**, as many as you like.

Everything can be changed later under House. A media server (Jellyfin; Emby and Plex are not tested yet) can be connected as well, but it is not needed.

**Several copies of one film.** Under House, Copies, you say which kinds you want, for example a 4K copy from the disc shown as 15/70 film, a 4K web copy shown as DCP, and a 1080p copy shown as 35 mm film. Each has its own wishes, its own type and its own folder. When you ask for a film you tick the copies you want.

**With the Starlight theater.** This needs [Starlight](https://github.com/TryToTilt/Starlight) 1.1 or later. Start Starlight OS once by itself; the theater then finds it. It shows your copies, and films can be asked for on its tablet.

**On a phone or a tablet.** House, Phone and tablet. It is off at first, needs a password of your choice and uses Tailscale, so that nothing is open to the internet.

## Where things are
- Your settings, keys and the list of films: `%LOCALAPPDATA%\Starlight\OS`. Keys are encrypted by Windows and stay on this computer. A new version of the program leaves this folder alone; it makes a copy of its database before it changes anything (`backups`).
- Your films: only in the folders you chose. Starlight OS never deletes or overwrites a film that it did not fetch itself.
- To update: close Starlight OS and replace the program folder. To remove it: delete the program folder, and the folder above when you do not need the settings any more.
- A log for when something does not work: `logs` in the same folder. Keys and passwords are never in it.

Parts by others are listed in NOTICE.txt. This product uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB.
