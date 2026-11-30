# Tiko Editor for Windows with tiko language support and AI assistant

This is the Tiko editor 1.3.2 (https://github.com/PaulSquires/tiko-editor) built from the
sources of the Linux port (see PORTING.md), which add:

- **The tiko programming language** (https://github.com/PaulSquires/tiko-lang): `.tiko`, `.ti`
  and `.tko` files build with the tiko compiler, with errors in Compiler Results, build and run,
  `tiko.toml` packages (`tiko build`), errors as you type, hover and F12 (tiko-lsp), tiko
  keywords and `"""` block strings highlighted, F1 on the tiko wiki, debugging with gdb.
- **Environment Options > Compilers**: choose fbc or tiko for `.bas/.bi/.inc` and for
  `.tiko/.ti/.tko`, the tiko compiler's path, the language server and the debugger.
- **AI assistant** (View > View AI Assistant, Ctrl+Shift+A): chat with Claude (Anthropic API) or
  OpenAI about the current file, explain compile errors, insert suggested code. Keys:
  `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`, or Environment Options > AI Assistant.

## Setup

1. Unzip anywhere (a path without spaces) and run `tiko.exe`. FreeBASIC works out of the box
   (bundled toolchain).
2. For the tiko language: unpack the tiko-lang toolchain so that `tiko-lang\tiko.exe` is next to
   this folder (or in `%USERPROFILE%\tiko-lang`, or on the PATH, or choose it in Environment
   Options > Compilers), and install LLVM 18 or newer (the compiler needs
   `C:\Program Files\LLVM\bin\clang.exe`).

## Notes

- A `.tiko` file is an editor project only when it starts with `' PROJECT FILE`; any other
  `.tiko` file is tiko source code.
- `bin\Lexilla64.dll` is a new build of the "tiko" lexer (source: `src\lexer`).
- "Debugger: lldb" (uses `bin\tiko-lldb-mi.exe` and LLVM's `lldb-dap.exe`, which needs Python
  3.10 on the PATH) is included but untested; gdb is the default and works for tiko programs.
- Tested under Wine 10 with tiko 0.1.4 and LLVM 19.1.7, not yet on a real Windows machine.
- Large files open quickly (the upstream parser needed minutes for a 19 MB file).
- To rebuild: `_compile.bat` (in `src`: `..\toolchains\...\fbc64.exe tiko.bas tiko.rc -x ..\tiko.exe`).

License: GNU GPLv3 or later (LICENSE). Tiko editor (C) Paul Squires, PlanetSquires Software.
