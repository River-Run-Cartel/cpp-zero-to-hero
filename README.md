![C++ Zero to Hero — free introduction by PlsDntChase](hero.svg)

# C++ Zero to Hero
### By PlsDntChase | Free introduction

**Learn to write, break, fix and ship real C++.**

Programming isn't magic. It's explaining what you want to a computer that takes every word literally. Miss a semicolon and it starts writing your obituary in red text.

This course is for absolute beginners. No experience, expensive GPU, paid editor or AI coding subscription required. You will learn core C++20, build useful software and gradually move toward debugging, testing and shipping an application of your own.

## Free orientation · approximately 10 minutes

### 1. What you actually need

- A computer with a writable folder, terminal and a plain-text editor.
- A C++20-capable compiler and standard library.
- Windows: install the Desktop development with C++ workload and a Windows SDK from [Microsoft](https://code.visualstudio.com/docs/cpp/config-msvc). Open the x64 Native Tools Command Prompt. Type `cl` to check it is available.
- Linux or macOS: use a suitable GCC or Clang toolchain; check with `g++ --version` or `clang++ --version`. Follow your operating system's official installation guidance if neither is installed.

Installation may take longer than the lesson. No need to install every compiler.

### 2. Meet your first program

Save this as [`first_step.cpp`](first_step.cpp) in a writable practice folder. A source file is plain text. The compiler and linker turn it into an executable that the operating system can run.

```cpp
#include <iostream>

int main()
{
    std::cout << "First step: done!\n";
    return 0;
}
```

What happened? The header provides the standard output facilities, the program starts in `main`, and `std::cout` writes the message. The semicolon terminates the statement and `\n` starts a new line. The return value zero conventionally means success.

### 3. Build it, then run it

Open the compiler-ready terminal in the same folder as the file.

**Windows developer command prompt** (not an ordinary PowerShell window):

```bat
cl /EHsc /std:c++20 /W4 first_step.cpp /Fe:first_step.exe
first_step.exe
```

**Linux/macOS with GCC:**

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic first_step.cpp -o first_step
./first_step
```

If using Clang instead, replace `g++` with `clang++`. Run the executable only after a successful build; if a build fails, you may still have an old executable.

Expected output:

```text
First step: done!
```

### 4. Try this

Change the message to `I made a program!` and rebuild. Predict the output before you run it. If it does not change, check that you saved the correct file and successfully rebuilt.

Next, remove the semicolon after the output statement. Try compiling again. The compiler should reject it. Restore the semicolon, rebuild and run.

Congratulations. You've completed the core programming loop: write, compile, run, observe, fix. The computer survived. So did you.

**Quick self-check:** What is the difference between source and executable? Why rebuild after changes? Why shouldn't you run an old executable after a failed compile?

## What the full series covers

| Stage | Topics |
|---|---|
| 1. First steps | Compiler, variables, input/output, decisions, loops |
| 2. Useful programs | Functions, strings, arrays, vectors, references, CLI project |
| 3. Real C++ | Classes, ownership, RAII, copy/move, containers |
| 4. Reliable code | Algorithms, errors, files, templates, multi-file builds |
| 5. Stop guessing | Debugging, testing, performance, ranges, concurrency |
| 6. Ship it | Architecture, native Windows UI, modern C++, release, capstone |

30 full written lessons completed (about 29 hours 35 minutes of planned guided work and labs). These estimates are not a deadline or a guarantee of mastery.

## Membership

**Free:** this introduction and public previews.

**Paid course units: A$5 each (one-time web purchase), A$30 for all six.** Buy only the unit you need. Each includes five complete written lesson kits, source examples, exercises, quizzes, answers, QA notes, unit artwork and extra practice prompts. Recorded videos are not yet available. No membership subscription is required. Patreon displays a higher price for iOS purchases.

| Unit | Lessons | Purchase |
|---|---|---|
| 1. First Steps | 01–05 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-179345559) |
| 2. Useful Programs | 06–10 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-179345663) |
| 3. Real C++ | 11–15 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-c-179345704) |
| 4. Reliable Code | 16–20 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-179345722) |
| 5. Stop Guessing | 21–25 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-179345738) |
| 6. Ship It | 26–30 | [A$5 on Patreon](https://www.patreon.com/PlsDntChase/posts/c-zero-to-hero-179345753) |

[Browse all six units on Patreon](https://www.patreon.com/cw/PlsDntChase/shop). The previous full-library subscription is closed to new members; this GitHub orientation remains free.

Technical QA: this free example, the edited version and the intentional missing-semicolon failure were checked with GCC 14.2 on Linux. The Windows/MSVC learner paths for the first three full lessons were independently tested on Windows 11 x64; other native Windows paths and macOS/Clang remain untested. Individual lesson QA reports disclose actual verification and limitations.

Copyright PlsDntChase. You may copy, modify and run the free example for your own learning. The full members-only kits are separate and are not included here.
