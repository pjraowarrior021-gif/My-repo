<div align="center">

<img src="docs/images/banner.png" alt="My-repo: First C program printing Hello, World!" width="100%" />

# My-repo

**My first GitHub repository.** A minimal C starter program compiled with GCC that prints `Hello, World!`.

[![Language: C](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)](main.c)
[![Compiler: GCC](https://img.shields.io/badge/Compiler-GCC-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](#build--run)

[Output](#output) · [Source](#source) · [Build & Run](#build--run)

</div>

---

## Output

<img src="docs/images/terminal.png" alt="Terminal compiling main.c with GCC and printing Hello, World!" width="100%" />

## Source

[`main.c`](main.c):

```c
#include <stdio.h>

int main() {
    printf("Hello, World!");
    return 0;
}
```

## Build & Run

```bash
gcc main.c -o workshop && ./workshop
```

On Windows PowerShell:

```powershell
gcc main.c -o workshop.exe
.\workshop.exe
```

## Files

- `main.c`: Hello World program
- `.gitignore`: Ignores compiled `*.exe` binaries
- `recipes/` & `pr-notes.md`: Optional GitHub PR Assessment scripts (Node.js 22+ & `gh`)
