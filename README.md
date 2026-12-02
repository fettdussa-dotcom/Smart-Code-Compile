# SmartCompile

**A right-click "Compile" option for Windows that reads your code and builds the right command for it.**

Instead of one fixed compile command, SmartCompile looks at each source file, works out the compiler, flags and libraries it needs, runs the build in a console window, and offers to run the result.

For example, right-clicking a C++ file that uses threads and Winsock builds:

```
g++ -std=c++17 -O2 -pthread network_scanner.cpp -o network_scanner.exe -lws2_32
```

## Features

- **Per-file detection.** Flags and libraries are chosen from what the code actually uses (`#include`s, `#pragma comment(lib, ...)`, language features, entry points).
- **Many languages.** C, C++, C#, Java, Rust, Go, Python, TypeScript, Kotlin, Swift, Zig, Nim, D, Haskell, Fortran, Pascal, NASM assembly, Dart, OCaml, COBOL, Crystal, Odin. JS, Ruby, PHP, Perl and Lua get a syntax check or bytecode compile.
- **Multi-file C/C++.** Follows `#include "local.h"` and also compiles the matching `local.cpp` / `local.c`.
- **Smart C/C++ handling:**
  - Picks `c++17`, `c++20` or `c++23` based on the features used.
  - Adds `-pthread`, `-fopenmp`, `-mwindows`, `-municode` when needed.
  - Maps ~60 headers to link libraries (`winsock2.h` → `-lws2_32`, `iphlpapi.h` → `-liphlpapi`, `curl/curl.h` → `-lcurl`, SDL, OpenGL, OpenSSL, Boost, ...).
  - Uses `pkg-config` when available for libraries such as SDL2, OpenCV and GTK.
  - Falls back to clang or MSVC `cl` if `g++`/`gcc` isn't installed.
  - Compiles in WSL if the code only uses Linux headers.
- **Project-aware.** Uses `cargo` when there's a `Cargo.toml`, `go build` for Go modules, `dotnet build` for `.csproj`, and `tsc -p` for `tsconfig.json`.
- **Manual override.** Add a `compile:` comment to any file to use your own command.
- **No admin rights needed.** Installs to the current user only.

## Requirements

- Windows 10 or 11 with PowerShell 5.1+ (already included in Windows)
- The compilers for the languages you use, available on your `PATH` (for C/C++, [MSYS2](https://www.msys2.org/) or [winlibs](https://winlibs.com/) MinGW-w64 works well)

If a compiler is missing, SmartCompile tells you what to install.

## Install

1. Download `SmartCompile.ps1` and `Install-SmartCompile.ps1` into the same folder.
2. Open PowerShell in that folder and run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-SmartCompile.ps1
   ```

3. Right-click a source file and choose **Smart Compile**.

On Windows 11 the entry is under **Show more options** (or hold **Shift** while right-clicking).

### Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File .\Install-SmartCompile.ps1 -Uninstall
```

## Manual override

Put a `compile:` line in the first 40 lines of any file and it is used instead of auto-detection:

```cpp
// compile: g++ -std=c++20 -O3 {file} -o {out} -lws2_32 -lmswsock
```

```python
# compile: pyinstaller --onefile --windowed {file}
```

| Placeholder | Meaning |
|---|---|
| `{file}` | the source file name |
| `{name}` | file name without extension |
| `{out}` | `<name>.exe` |
| `{dir}` | the file's folder |

Comment markers `//`, `/* */`, `#`, `;`, `--`, `%`, `'`, `rem` and `::` are all recognised.

## Settings

Edit the top of `SmartCompile.ps1`:

| Setting | Default | Effect |
|---|---|---|
| `$Optimize` | `-O2` | Optimisation level for gcc/clang |
| `$AskToRun` | `$true` | Ask "Run it now?" after a successful build |
| `$StaticLink` | `$false` | Add `-static` so the `.exe` runs without MinGW DLLs |

## Limitations

- The header-to-library table is fixed. For a library it doesn't know, use a `compile:` line.
- Multi-file auto-discovery works for C and C++ only, and only for local `#include "..."` pairs.
- C# without a `.csproj` uses the older built-in `csc`; add a project file to use modern C#.
- Detection is regex-based, so unusual code (heavy macros, conditional includes) may need a manual override.

## How it works

The installer copies `SmartCompile.ps1` to `%LOCALAPPDATA%\SmartCompile` and registers a context-menu entry under `HKCU\Software\Classes\*\shell\SmartCompile`, restricted to source-file extensions. The entry runs the script with the clicked file as its argument.

## Contributing

Issues and pull requests are welcome, especially new language handlers and header-to-library mappings.

## License

[![License: MIT](https://shields.io)](https://opensource.org)

