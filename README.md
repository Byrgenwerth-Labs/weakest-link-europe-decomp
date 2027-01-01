<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="The Weakest Link. Europe, 2001. The show still has its lines. With the share of its functions and code matched so far." width="100%">
</picture>

<div align="center">

*A byte-matching decompilation of The Weakest Link (Europe)*<br>
*(PlayStation 2): C that the original compiler turns back*<br>
*into the game's own instructions, function by function.*

</div>

<div align="center">

<sub>[status](docs/status.svg) &nbsp;·&nbsp; [what the code revealed](NOTES.md) &nbsp;·&nbsp; [which C gives which code](docs/idioms.md) &nbsp;·&nbsp; [the source rules](AGENTS.md)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-how-it-works-dark.svg">
  <img src="docs/readme/heading-how-it-works-light.svg" alt="How it works" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/how-it-works-dark.svg">
  <img src="docs/readme/how-it-works-light.svg" alt="The source in src/ is compiled again with the original compiler and options, and compared with the original, function by function." width="100%">
</picture>

A byte-matching decompilation of **The Weakest Link (Europe)**, PlayStation 2, SLES-50503, 10 September 2001. The executable has debug info in stabs, so types, names, source files and lines are the originals.
The French release, compiled three months later from the same files, is finished as well: https://github.com/Byrgenwerth-Labs/maillon-faible-france-decomp.

The game's own code was built unoptimised, and the ten files of its movie player with `-O2`. Traveller's Tales' library nu2 has names only, and isn't part of this project.

**Progress: done.** All 247 functions of the game's own code (299,980 bytes, 30 files) compile to the original's bytes, with all constants and variables.

NOTES.md says how the compiler was found, which odd forms the source has and why, and what isn't known.

<a id="setup"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-setup-dark.svg">
  <img src="docs/readme/heading-setup-light.svg" alt="Setup" width="100%">
</picture>

1. Put the disc's `SLES_505.03` in `orig/`. SHA-1: `40dacd9cdbaa986c3a478d5e21f44dbb46d78ead`. With the French `SLES_507.09` beside it (Le Maillon Faible, SHA-1 `048ec68d62468fabca76400e70ff099a27ac43bf`), `near` can compare the two; nothing else needs it.
2. Get `ee-gcc2.9-991111` from [decompme/compilers](https://github.com/decompme/compilers), in a folder of its name under `~/ps2-compilers`. For another place, change "compilers" in `config/toolchain.json`,
   or set `HH_COMPILERS` in both Windows and WSL. It is a Linux program. The scripts are written for Windows and run it in WSL; plain Linux isn't tested.
3. `python tools/extract.py`, then `python tools/build.py --types`: all 2,098 layout checks must pass.
4. Build the C tools with the host `gcc` in WSL: `wsl.exe -e make -C tools`. They go to `build/bin/`.
5. `python tools/compare.py` must say `247 of 247 functions match`, and `wsl.exe -e build/bin/rules` must report 0 [match] findings.

You need Python 3.9 or later. `pip install capstone` adds instruction text to the listings.

<a id="working-on-a-function"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/heading-working-dark.svg">
  <img src="docs/readme/heading-working-light.svg" alt="Working on a function" width="100%">
</picture>

```
python tools/show.py insert_number                      # prototype, locals, original source lines and instructions with names
python tools/show.py weaklnk2.c                         # a file's variables and functions, in order
python tools/compare.py --todo 20                       # the smallest functions still to do
python tools/compare.py                                 # the gate: build what changed and compare everything
```

The C tools run in WSL. From PowerShell, put `wsl.exe -e` in front:

```
build/bin/draft insert_number                           # a first draft in C; also FILE.c, or all -o DIR
build/bin/match insert_number                           # compile, compare, and show what differs by statement (-a: every instruction)
build/bin/match code/weaklnk2.c                         # one line for each function in the file
build/bin/near insert_number                            # near-twins in this game, and in the releases of tools/near.conf
build/bin/rules                                         # check src/ against the source rules (exit code 1: a [match] rule is broken)
```

- Below a MATCH, `structure:` means that the bytes are right but the original was written in another form. Settle those that show another structure, such as an `else` or a value in a declaration, before a function is finished.
  Missing braces and line breaks are layout.
- `DECLARE` lines are about variables: size, contents, static or not. `CONSTANTS` lines, only from `compare.py`, are about the constants of a file as a whole.
- In a draft, `??` marks something it doesn't express. `bash tools/draft_measure.sh`, from Git Bash, drafts everything and prints the score: 144 of the drafts match untouched.
- To use another source folder: `match -s DIR`; `HH_SRC` for `near` and `rules`; `HH_SRC` and `HH_BUILD` for `compare.py`. `HH_JOBS` is the number of files that are compiled at once.

A function counts as matched when its length and every instruction are identical, every address points at the same function, variable or constant as in the original, and it declares
the same static variables. It must also pass the [match] rules (`rules`); until then it is MATCH-PENDING.

<table>
<tr>
<td>
<details>
<summary><b>The progress map</b></summary>

<img src="docs/status.svg" alt="Progress map" width="780">

<sub>Left: every function in address order; green is matched, yellow-green is open. Right: every source file, sized by its functions, filled from the bottom with its matched share. `python tools/status_chart.py` redraws it from `config/functions.csv` and `notes/open/`. `python tools/progress_report.py FILE` writes an objdiff report for [ByteMatch](https://bytematch.dev); it counts every function, the libraries included.</sub>

<!-- status:figures -->247 of 247 functions matched (100%), 299,980 of 299,980 bytes (100%).

<!-- whole:figures -->With the libraries that the program contains: 871 of 2,074 functions (42.00%), 410,432 of 818,568 bytes (50.14%). [ByteMatch](https://bytematch.dev/Byrgenwerth-Labs/weakest-link-europe-decomp) shows these.

<!-- linked:figures -->Linked: 28 of 29 files, 297,760 of 299,980 bytes (99.26%), come out of the linker as they are in the original, with their constants and variables. [`config/linked.csv`](config/linked.csv) says why the others don't yet: a function is open, or variables stand in another order. `python tools/link.py --write` repeats it, after `tools/compare.py`. What this project doesn't have is known to the linker only by its address.

</details>
<details>
<summary><b>What is missing</b></summary>

The map and the first line of figures count the code of `src/`: 299,980 of the 872,248 bytes of code in the executable (34%). The rest isn't here:

| What | Functions | Bytes | |
|---|---|---|---|
| **The studio's own:** nu2, Traveller's Tales' library | 1037 | 364,432 | **not decompiled**; it has no types or lines of source in the debug info |
| Libraries that come with the tools: Sony's, the C library, GCC's | 116 | 25,176 | part of every PS2 game |
| Without a name: the space between functions, and small pieces of the libraries |  | 4,000 |  |

The programs for the vector units, 49,136 bytes, are here: 11 files in [`vu/`](vu), in the language of Sony's assembler. `python tools/vu.py check orig/SLES_505.03 vu` compares them with the original, and all are identical. The figures don't count them.

More of the program's code is in [`named/`](named), compared by the functions' names alone, because it has no debug info or isn't the studio's: those parts of Sony's libraries, of the C library (newlib) and of GCC's own functions that are solved in one of these projects and have exactly the same instructions here (`named/shared/`). Of its 674 functions 624 match (110,452 bytes), with everything they refer to; 50 still differ. `python tools/named.py` compiles and compares them, and [`config/named.csv`](config/named.csv) lists each with its state. These are first versions; the names of types, members, parameters and of some files are ours. The map doesn't count them; the figures with the libraries do. newlib and GCC's library are other people's work under their own licences: `named/shared/newlib/COPYING.NEWLIB`, `named/shared/newlib/COPYING.GCC` and the heads of the files.

[`config/left_out.csv`](config/left_out.csv) names every function of it.

**Before any code is left out of this project, for whatever reason, the project's owner has to be asked.** That goes for people and for AI agents alike.

</details>
<details>
<summary><b>Compiler</b></summary>

| | |
|---|---|
| Compiler, assembler | Sony `ee-gcc 2.9-991111`, C, without any workaround |
| Flags | `-O0 -g -G8`; assembler `-g -G8` |
| the movie player: SS_MPEG.c, read.c, readbuf.c, audiodec.c, vibuf.c, videodec.c, vobuf.c, disp.c, util.c, strfile.c | `-O2` in place of `-O0` ("optimised" in `config/toolchain.json`) |

NOTES.md, "The compiler", has the evidence.

</details>
<details>
<summary><b>Layout</b></summary>

| Path | |
|---|---|
| `src/code/`, `src/header/` | the decompiled C, in the original's folders. `code/unnamed/unit018.c` is a file of tables whose name isn't recorded |
| `include/types.h`, `constants.h`, `functions.h`, `globals.h` | generated from the debug info; don't edit |
| `include/library.h` | the library functions that the game calls, nu2's and Sony's, and our macros. Written by hand |
| `config/` | the compiler settings, and generated lists of functions, variables and symbols |
| `tools/` | extraction, build, comparison, drafts and the rule checker. `tools/game.h` and the top of `tools/stabs.py` have what is particular to this game |
| `docs/idioms.md` | which C gives which instructions |
| `NOTES.md`, `AGENTS.md` | what is known and what isn't; the source rules |

</details>
<details>
<summary><b>Is the comparison to be trusted?</b></summary>

`build/bin/mutate` plants a mistake in the matching functions and compares again. Two rounds (`mutate -s src -n 2 -r 81`) planted 418 mistakes in the finished source (2026-12-25), and 410 of them compiled. 405 were noticed. The other 5 stand in 4 places, and none is a hole, because they compile to the same code:
`while (2)` for `while (1)` twice, another array of the same size inside `sizeof()`, and two exchanged `case` labels with the same statement.

The self-tests of the tools are in [Hard Hitter Tennis](https://github.com/Byrgenwerth-Labs/hard-hitter-tennis-decomp), where the tools come from.

</details>
<details>
<summary><b>Not done yet</b></summary>

- The game was never run for this project. What the comments say about it comes from reading the code.
- There is no link step: functions are compared one by one, and no complete executable is built.
- Sony's libraries are not covered, and of nu2 only what is in `named/`. The programs of the vector units are in `vu/`, and the figures don't count them.
- 33 locals of the movie player and three of its small inline functions have names from other games with the same player, because this one's debug info doesn't list them. NOTES.md says which games.

</details>
<details>
<summary><b>Licence</b></summary>

The project's own work is dedicated to the public domain under [CC0 1.0](LICENSE). That isn't every file: [LICENSE](LICENSE) names what it doesn't cover, among it code and libraries by others, which keep their own licences (some the GNU General Public License), the pictures of this page, and the game itself.

</details>
<details>
<summary><b>Disclaimer</b></summary>

No executable, picture, sound or other file of the game is in this repository, and neither is a compiler. You need your own copy of the game. The texts that stand in its code are here, because the
source doesn't match without them: the menus, what the show says, its contestants, and in `frontend.c` the credits. They belong to their owners. This is an unofficial project, not connected with the game's
developer or publishers, nor with the television show.

Rights holders who have a concern about this repository can write to the e-mail address on
[the organization's GitHub profile](https://github.com/Byrgenwerth-Labs).

</details>
</td>
</tr>
</table>
