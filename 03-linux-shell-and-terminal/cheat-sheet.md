# Chapter 4 Command Cheat Sheet

> **Chapter:** Linux Shell and Terminal
> **Purpose:** Quick reference for commands introduced in this chapter.

## Terminal and Shell

| Command | Description |
|---------|-------------|
| `echo $SHELL` | Display the current shell |
| `bash` | Start a Bash session |
| `exit` | Exit the current shell |
| `clear` | Clear the terminal |

---

## System Information

| Command | Description |
|---------|-------------|
| `whoami` | Display current user |
| `hostname` | Display system hostname |
| `pwd` | Print current working directory |
| `date` | Display current date and time |

---

## Help

| Command | Description |
|---------|-------------|
| `man` | Open manual pages |
| `info` | Open GNU documentation |
| `--help` | Display command help |
| `whatis` | One-line command description |
| `apropos` | Search command descriptions |

---

## History

| Command | Description |
|---------|-------------|
| `history` | Show history |
| `!!` | Repeat previous command |
| `!number` | Run a numbered history command |

Shortcut:

```text
Ctrl + R
```

---

## Redirection

| Symbol | Description |
|---------|-------------|
| `>` | Overwrite output |
| `>>` | Append output |
| `<` | Redirect input |
| `2>` | Redirect errors |
| `&>` | Redirect output and errors |

---

## Pipes

| Command | Description |
|---------|-------------|
| `grep` | Search text |
| `sort` | Sort lines |
| `uniq` | Remove adjacent duplicates |
| `wc` | Count lines, words, and characters |
| `head` | Show beginning of file |
| `tail` | Show end of file |

---

## Environment Variables

| Command | Description |
|---------|-------------|
| `printenv` | Display exported variables |
| `env` | Display environment |
| `export` | Export variable |
| `unset` | Remove variable |

Common variables:

```text
HOME
PATH
PWD
USER
SHELL
```

---

## Shell Customization

| Command | Description |
|---------|-------------|
| `alias` | List aliases |
| `unalias` | Remove alias |
| `source ~/.bashrc` | Reload Bash configuration |
| `echo $PS1` | Display prompt format |

