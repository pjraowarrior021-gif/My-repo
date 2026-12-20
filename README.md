<div align="center">

<img src="docs/images/banner.png" alt="My-repo — my first GitHub repository: a Hello World program in C" width="100%" />

# My-repo

**My first GitHub repository** — a starter C program that prints `Hello, World!`, created during an introductory workshop.

[![Language: C](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)](main.c)
[![Compiler: GCC](https://img.shields.io/badge/Compiler-GCC-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](#build--run)
[![Milestone: First Repo](https://img.shields.io/badge/Milestone-First_Repository-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pjraowarrior021-gif)

[Overview](#overview) · [Terminal Output](#terminal-output) · [Files](#files) · [Source](#source) · [Build & Run](#build--run)

</div>

---

## Overview

This is where the journey started: the very first repository on my GitHub. It contains one tiny C program whose GCC build prints `Hello, World!` — proof that the toolchain works and a first step toward bigger projects.

## Terminal Output

<img src="docs/images/terminal.png" alt="Terminal showing gcc main.c -o workshop.exe, then running workshop.exe which prints Hello, World!" width="100%" />

<p align="center"><sub><b>Actual output</b> — compiled with GCC and run on Windows.</sub></p>

## Files

- `main.c` — Basic C program printing `Hello, World!` to stdout
- `.gitignore` — Ignores compiled `*.exe` build outputs

## Source

```c
#include <stdio.h>

int main() 
{
    printf("Hello, World!");
    return 0;
}
```

## Build & Run

Compile with `gcc` and run:

```bash
gcc main.c -o workshop
./workshop
```

On Windows PowerShell:

```powershell
gcc main.c -o workshop.exe
.\workshop.exe
```

Output:

```text
Hello, World!
```

## PR Artifacts

The Assessment recipe requires Node.js 22+ and an authenticated GitHub CLI. Edit `pr-notes.md` with the change summary and specific review checks. Omit `--publish` for the local preview at `out/assessment.md`; append it to attach the Assessment to the pull request:

```bash
node recipes/assessment.mjs OWNER/REPO PR_NUMBER pr-notes.md
node recipes/assessment.mjs OWNER/REPO PR_NUMBER pr-notes.md --publish
```
