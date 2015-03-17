This document contains notes on my setup.

## Emacs
### F# Intellisense
Intellisense may not work automatically in FSharp mode. If so, confirm that `fsharp-compiler` is set. If it isn't, use the following command:

    (setq fsharp-compiler fsharpc)

### F# Autocomplete

Use the `C-c C-.` key binding for autocomplete.