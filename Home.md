# Leansi Wiki Source

Leansi is a Lean 4 library for building terminal output from structured documents instead of raw strings. It combines document composition, styling, alignment, layout helpers, terminal capability detection, and ready-made widgets such as boxes, trees, and progress bars.

This `/doc` directory is organized as source material for a future GitHub Wiki. It is split into two parts:

- [User documentation](User-Documentation): how to use the library to improve terminal output in CLI programs.
- [Implementation-oriented documentation](Implementation Oriented Documentation): how the library is structured internally, including helpers and rendering details.

## Recommended Reading Order

1. [User overview](User-Documentation)
2. [How to use these docs](How-to-use-these-Docs)
3. [Doc](Doc)
4. [Doc styling](Doc-styling)
5. [Alignment](Alignment)
6. [Layout primitives](Layout-Primitives)
7. [Layout.columns](Layout.columns)
8. [Box](Box)
9. [Tree](Tree)
10. [Progress bars](Progress-Bars)
11. [Rendering](Rendering)

## Coverage

The user section documents all public, user-relevant functionality exported by the repository, including:

- structured documents via `Doc`
- document-level styling helpers in `leansi.Doc`
- low-level style values and style combination
- rendering and printing
- terminal color support and terminal dimension detection
- alignment and layout helpers
- `Layout.columns` and `Layout.vcat`
- `box`
- `tree` and `forest`
- `progressBar` and `simpleProgressBar`

Public helpers that are mainly implementation support rather than intended end-user entry points are documented in the internal section instead of receiving standalone user pages.
