<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-Exercises/main/Terminal/liascript-terminal.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Working in the Terminal

Most professional software work happens in a terminal: you type a command, the computer runs it, and you read what comes back. This activity walks you through the commands you will use every week. Each part has a short explanation, something to try, and a check for understanding. Open a terminal beside this page and type every command yourself; typing them is how you remember them.

**What you will be able to do**

- Move around the file system and say where you are.
- Read file permissions and change them.
- Join commands with pipes and send output to a file.
- Set an environment variable and explain PATH.
- Edit a file with nano or vim.
- Use git, make, and man pages from the command line.

**How to follow along.** On macOS or Linux, open the Terminal app. On Windows, open WSL (Ubuntu) or use a Codespace from your course repository. Every command below was run in a fresh Linux container before this page was published, so what you see here is what you should get. Your folder names will differ.

> A line that starts with `$` is a command. Type everything after the `$`. The lines under it are what the computer prints back.

# Part 1: Where Am I?

## Discuss

Where does a file live? On your laptop it is a folder inside a folder inside a folder. The terminal always has a *current directory*, the folder it is "standing in".

## Do

```bash
$ pwd
/home/student
$ ls
$ mkdir practice
$ cd practice
$ pwd
/home/student/practice
$ cd ..
$ pwd
/home/student
```

- `pwd` prints the current directory.
- `ls` lists what is in it. Try `ls -l` for details and `ls -a` to see hidden files, whose names start with a dot.
- `mkdir NAME` makes a folder. `cd NAME` goes into it. `cd ..` goes up one level. `cd` alone goes home.

A path that starts with `/` is *absolute* (from the top of the disk). Any other path is *relative* to where you are. `~` is shorthand for your home folder.

Which command shows the folder you are standing in?

[( )] `ls`
[(X)] `pwd`
[( )] `cd`
[( )] `mkdir`
***
`ls` lists what is inside the folder. `pwd` ("print working directory") says which folder it is.
***

If you are in `/home/student/practice`, where does `cd ..` take you?

[( )] `/home`
[(X)] `/home/student`
[( )] `/`
[( )] `/home/student/practice/..` stays put
***
`..` always means the parent folder, one level up.
***

# Part 2: Files and Permissions

## Discuss

Who is allowed to read, change, or run a file? On a shared computer, the answer matters.

## Do

```bash
$ cd ~/practice
$ echo "echo hello from a script" > hello.sh
$ ls -l hello.sh
-rw-r--r-- 1 student student 25 Dec 17 10:00 hello.sh
```

Read the first column in three groups of three: the owner (`rw-`), the group (`r--`), and everyone else (`r--`). The letters mean read, write, and execute. This file cannot be run yet, because nobody has `x`.

```bash
$ ./hello.sh
bash: ./hello.sh: Permission denied
$ chmod +x hello.sh
$ ls -l hello.sh
-rwxr-xr-x 1 student student 25 Dec 17 10:00 hello.sh
$ ./hello.sh
hello from a script
```

`chmod +x FILE` adds execute permission. You can also write the permissions as numbers: `chmod 644 FILE` means owner read and write, everyone else read only. `chmod 755 FILE` adds execute for everyone.

Other file commands you will use daily: `cp A B` copies, `mv A B` moves or renames, `rm FILE` deletes (there is no trash can, so check before you press Enter), `cat FILE` prints a file, and `less FILE` lets you page through it (press `q` to quit).

A file shows `-rw-r-----`. Who can read it?

[[X]] the owner
[[X]] the group
[[ ]] everyone else
***
The middle three characters, `r--`, give the group read access. The last three, `---`, give everyone else nothing.
***

# Part 3: Pipes and Redirection

## Discuss

Each small tool does one job. What can you do when you connect several of them?

## Do

```bash
$ cd ~/practice
$ printf "pear\napple\nfig\napple\n" > fruit.txt
$ cat fruit.txt
pear
apple
fig
apple
$ sort fruit.txt
apple
apple
fig
pear
$ sort fruit.txt | uniq
apple
fig
pear
$ sort fruit.txt | uniq -c | sort -rn
      2 apple
      1 pear
      1 fig
```

- `>` sends output to a file, replacing what was there. `>>` adds to the end of the file.
- `<` feeds a file to a command as input.
- `|` (a pipe) feeds one command's output to the next command's input.
- `2>` sends error messages to a file, apart from normal output.
- `wc -l FILE` counts lines. `grep WORD FILE` prints the lines containing WORD. `head` and `tail` show the first or last lines.

Try it: count how many lines of `fruit.txt` contain the letter `p`.

```bash
$ grep p fruit.txt | wc -l
3
```

What does `ls > files.txt` print on the screen?

[( )] the list of files
[(X)] nothing, because the output went into `files.txt`
[( )] an error, because `files.txt` does not exist yet
***
`>` creates the file (or replaces it) and puts the output there.
***

# Part 4: Environment Variables and PATH

## Discuss

How does the terminal know where to find `ls`? It looks through a list of folders.

## Do

```bash
$ GREETING=hello
$ echo $GREETING
hello
$ bash -c 'echo "child sees: $GREETING"'
child sees:
$ export GREETING=hello
$ bash -c 'echo "child sees: $GREETING"'
child sees: hello
```

A variable you set is private to this terminal until you `export` it, which hands a copy to the programs you start. `env` lists all of them.

The one you will use most is `PATH`: a colon-separated list of folders the terminal searches when you type a command name.

```bash
$ echo $PATH
/usr/local/bin:/usr/bin:/bin
$ which ls
/usr/bin/ls
$ mkdir -p ~/bin
$ cp ~/practice/hello.sh ~/bin/hello
$ export PATH="$HOME/bin:$PATH"
$ hello
hello from a script
```

Your folder `~/bin` is now searched first, so `hello` runs from anywhere. To keep a setting for every new terminal, add the `export` line to `~/.bashrc` (or `~/.zshrc` on macOS).

You install a tool into `~/tools` but typing its name gives "command not found". What fixes it?

[( )] Run `chmod 777` on the file
[(X)] Add `~/tools` to `PATH`, or type the full path to the tool
[( )] Restart the computer
***
"Command not found" means the name was not in any folder on `PATH`.
***

# Part 5: Editing Files

## Discuss

Sometimes you only have a terminal, for example on a remote server. You need one editor you can use there.

## Do (nano, the gentle one)

```bash
$ nano notes.txt
```

Type some text. The commands are listed at the bottom: `^O` (Control and O) saves, then Enter confirms the name, and `^X` exits.

## Do (vim, the one that is everywhere)

```bash
$ vim notes.txt
```

Vim has *modes*. You start in **normal mode**, where keys are commands, not text.

| Keys | What happens |
|------|--------------|
| `i` | Insert mode: now you can type text |
| `Esc` | Back to normal mode |
| `:w` then Enter | Save |
| `:q` then Enter | Quit |
| `:wq` then Enter | Save and quit |
| `:q!` then Enter | Quit and throw away changes |
| `dd` | Delete the current line (normal mode) |
| `u` | Undo |
| `/WORD` then Enter | Search for WORD |

If vim seems frozen or your typing does strange things, press `Esc` and then type `:q!`. You are in normal mode, and that gets you out.

You opened vim and typed some letters, but nothing appears in the file. What happened?

[( )] The file is read only
[(X)] You are in normal mode; press `i` first to insert text
[( )] Vim crashed
***
Vim opens in normal mode, where letters are commands. `i` switches to insert mode.
***

# Part 6: git from the Command Line

## Discuss

How do you save versions of your work and share it with a teammate?

## Do

```bash
$ cd ~/practice
$ git init
$ git config user.name "Your Name"
$ git config user.email "you@example.edu"
$ git status
$ git add hello.sh fruit.txt
$ git commit -m "Add a script and a fruit list"
$ git log --oneline
```

The cycle is always the same: change files, `git status` to see what changed, `git add` to choose what goes in, `git commit -m "message"` to save a version. `git diff` shows changes you have not added yet. `git log --oneline` lists your commits.

To share, you connect to a repository on GitHub and push:

```bash
$ git remote add origin git@github.com:YOUR-NAME/practice.git
$ git branch -M main
$ git push -u origin main
```

`git clone URL` copies a repository to your computer, and `git pull` brings in new commits from others. Write a message that says *what changed and why*, because your teammates (and future you) will read it.

Put these in order: change a file, commit, add, status.

[[change a file, status, add, commit]]
***
Change the file, check `git status` to see it, `git add` to stage it, then `git commit` to save it.
***

# Part 7: make and man

## Discuss

Typing the same long commands over and over is slow and error prone. A `Makefile` gives a command a short name.

## Do

Create a file named `Makefile`. The indented lines must start with a tab, not spaces:

```make
greet:
	echo "building..."
	echo "done"

clean:
	rm -f fruit.txt
```

```bash
$ make greet
echo "building..."
building...
echo "done"
done
```

`make NAME` runs the commands under `NAME:`. Programmers use `make test` or `make build` so everyone on a team types the same thing.

When you do not remember what a command does, ask the manual:

```bash
$ man ls
```

Press `/` to search, `n` for the next match, and `q` to quit. Most commands also answer `--help`, for example `ls --help`. When a command fails, read the error message first; it usually names the problem.

# Wrap-Up

You can now find your way around, read permissions, connect commands, set variables, edit a file anywhere, and save work with git. Use the terminal for one thing every day this week, and it will get faster with practice.

**Check yourself.** Without looking back, write the command for each of these on paper, then check this page.

1. Make a folder named `lab1` and go into it.
2. Make a script runnable.
3. Show only the lines of `data.txt` that contain `error`, sorted.
4. Add `~/bin` to your `PATH`.
5. Save your work with git and a message.

> Answers: `mkdir lab1 && cd lab1`, `chmod +x FILE`, `grep error data.txt | sort`, `export PATH="$HOME/bin:$PATH"`, `git add . && git commit -m "message"`.
