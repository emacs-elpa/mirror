C# extension for the eglot LSP client, built around csharp-language-server
(csharp-ls): https://github.com/razzmatazz/csharp-language-server

Key features:

  - Registers csharp-ls as the eglot server for csharp-mode / csharp-ts-mode
  - Registers csharp-ls for `.cshtml' (Razor) files too, via a thin
    `web-mode'-derived `eglot-csharp-cshtml-mode', sharing the same
    connection as a project's .cs buffers rather than starting a second,
    redundant csharp-ls process
  - Enables `useMetadataUris' so that go-to-definition, go-to-implementation,
    and find-references all navigate into decompiled BCL/NuGet sources
  - Enables `razorSupport' so that `.cshtml' documents get diagnostics,
    hover, completion, and navigation from csharp-ls
  - Handles `csharp:/' URIs returned by csharp-ls by fetching the decompiled
    source via `csharp/metadata' and caching it to disk as a regular file

The `csharp:/' URI handler is modeled after eglot-java's `jdt://' handler:
https://github.com/yveszoundi/eglot-java/blob/main/eglot-java.el
Both write decompiled source to a per-project cache directory and return
the on-disk path so Emacs opens it as a normal file.

Usage:

  (require 'eglot-csharp)

  Then open any .cs file in a project that has a .sln or .csproj —
  `eglot-csharp-mode' activates eglot automatically via the mode hook.

Or activate manually:

  M-x eglot-csharp-mode

Sample minimal configuration (use-package):

  (use-package eglot-csharp
    :hook ((csharp-mode csharp-ts-mode) . eglot-csharp-mode))
