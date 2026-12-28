# mygit

A very small version control system in C++, written to find out what git does behind its commands. Everything it saves is a normal file in a normal folder, so you can open it and look.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/mygit-CLI/main/docs/img/desk.png">
  <img src="docs/img/desk.webp" width="100%" alt="A desk with a sheet of paper called list.txt, a tray called staging and three folders called commits. Each command moves a copy: mygit add puts it in the tray, mygit commit puts it in a new folder, and the HEAD flag moves to the newest folder.">
</picture>

<sub>A recorded run. Every folder keeps the whole list as it was at that moment.</sub>

## Try it

You need a compiler with C++17.

```bash
git clone https://github.com/VasudevCodeReaper/mygit-CLI.git
cd mygit-CLI
g++ -std=c++17 *.cpp -o mygit
```

```bash
./mygit init
echo "milk" > list.txt
./mygit add list.txt
./mygit commit "start the list"
echo "eggs" >> list.txt
./mygit add list.txt
./mygit commit "add eggs"
./mygit log
```

```
Commit: 2
Date: Mon Dec 28 17:52:11 2026
Message: add eggs
---------------------------
Commit: 1
Date: Mon Dec 28 17:52:11 2026
Message: start the list
---------------------------
```

## What it writes

| In `.mygit/` | |
| --- | --- |
| `HEAD` | The number of the newest commit. |
| `staging/` | Copies of the files you added. A commit empties it. |
| `commits/1/` | The files of commit 1, and `meta.txt` with the date and the message. |

To go back, copy the old file out of its folder:

```bash
cp .mygit/commits/1/list.txt list.txt
```

## What real git does differently

- It names a commit after a hash of what is in it. Here commits are counted: 1, 2, 3.
- Its commits cover the whole project. Here a commit holds only the files you added since the last one.
- It keeps the same content only once and compresses it. Here every commit is a full copy.
- Each commit knows the one before it, which is what makes branches possible.

## Limits

You add one file at a time, not a folder. Only the name of a file is kept, so `a/notes.txt` and `b/notes.txt` in the same commit overwrite each other.

Next: parent commits, branches, and hashes in place of numbers.

[MIT licence](LICENSE)
