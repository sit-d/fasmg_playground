# fasmg_playground

Collection of fasmg code samples and small projects.

*Don't forget to check out the wiki and discussions.*

## Repository map

This repository is a playground rather than a single buildable package. The main
areas are:

| Path | Contents |
| --- | --- |
| [`books/`](books/) | Notes and exercises inspired by low-level programming references, including Hacker's Delight snippets. |
| [`math/`](math/) | Numeric experiments, OEIS sequence generators, Project Euler solutions, and small fasmg/fasm math examples. |
| [`string/`](string/) | String handling and regular-expression experiments. |
| [`tut_vulkan/`](tut_vulkan/) | Early Vulkan tutorial experiments in fasmg, with examples under [`tut_vulkan/0-instance/`](tut_vulkan/0-instance/). |
| [`win32/`](win32/) | 32-bit Windows experiments, including the `asmgmini` sample. |
| [`win64/`](win64/) | 64-bit Windows examples and include experiments, including random-number generators, ShaderV, AutoHeap, langplay, and Notepad++ lexer/plugin work. |
| [`win64.coff/`](win64.coff/) | COFF-oriented 64-bit Windows include set and examples; see [`win64.coff/readme.txt`](win64.coff/readme.txt). |

## Notable subdirectories

- [`math/Project Euler/`](math/Project%20Euler/) collects solutions in several
  formats (`.asm`, `.g`, `.txt`, `.vbs`, and Mathematica notebooks). See
  [`math/Project Euler/About.txt`](math/Project%20Euler/About.txt) for the local
  conventions.
- [`math/oeis/`](math/oeis/) contains x86-64 sequence generators named after
  OEIS identifiers; see [`math/oeis/readme.txt`](math/oeis/readme.txt).
- [`win64/random/`](win64/random/) contains multiple PRNG implementations and
  period/reference notes in [`win64/random/readme.txt`](win64/random/readme.txt).
- [`win64/fasmg-npp/`](win64/fasmg-npp/) contains Notepad++ lexer/plugin
  experiments and an installation helper.
- [`win64/SubClass64/`](win64/SubClass64/) and
  [`win64.coff/SubClass64/`](win64.coff/SubClass64/) contain related subclassing
  examples for the two include styles.

## Build notes

There is no repository-wide build command. Most examples target Windows and are
intended to be assembled or built from their own directories using the local
`build.cmd`, `Makefile`, or comments near the sample source. Start with the
nearest readme/build file for the area you are exploring.
