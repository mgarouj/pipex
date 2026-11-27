<div align="center">

# 🔗 pipex

**Recreating the shell pipe `<` `|` `>` in C with `fork`, `pipe`, `dup2` and `execve`.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Topic](https://img.shields.io/badge/topic-UNIX%20processes-orange?style=for-the-badge)

</div>

---

## 📖 About

`pipex` reproduces the behavior of this shell command:

```bash
< file1 cmd1 | cmd2 > file2
```

with this program:

```bash
./pipex file1 "cmd1" "cmd2" file2
```

It's a hands-on introduction to **UNIX processes, file descriptors and inter-process communication** — the groundwork for `minishell`.

## ⚙️ How it works

```
 file1 ──► [ child 1: cmd1 ] ──pipe──► [ child 2: cmd2 ] ──► file2
            stdin = file1                stdin = pipe[0]
            stdout = pipe[1]             stdout = file2
```

1. `pipe()` creates a channel between the two commands.
2. `fork()` twice — one child per command.
3. Each child redirects its input/output with `dup2()`.
4. The command is resolved by searching each directory in `PATH`, then run with `execve()`.
5. The parent closes both pipe ends and `waitpid()`s for both children.

## ✅ Error handling

- Wrong number of arguments
- Missing / unreadable input file, unwritable output file (`perror`)
- Command not found or empty command
- Failed `pipe` / `fork`
- All memory freed on every error path

## 🛠️ Build & run

```bash
git clone https://github.com/mgarouj/pipex.git
cd pipex
make
```

```bash
./pipex infile "ls -l" "wc -l" outfile
# same as: < infile ls -l | wc -l > outfile

./pipex infile "grep hello" "cat -e" outfile
```

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
