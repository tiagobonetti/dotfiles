# Cheatsheets

Personal usage notes, keybindings, and answers to recurring questions for tools configured in this repo.

## Neovim (LazyVim)

### Open the file navigator drawer

Press `<Space>e` to open the file navigator. Press `<Space>E` to open it at the current working directory.

### Follow a local link in Markdown

Place the cursor on the link and press `gd` (marksman LSP). Works for `[text](other.md)`, `[text](other.md#section)`, and `[text](#heading)`.

- `gf` opens non-Markdown local files (e.g. `[script](../scripts/foo.py)`).
- `<C-o>` jumps back.

### Fold Markdown sections

Folds follow headings and fenced code blocks (Treesitter). Files open fully unfolded.

- `za` — Toggle fold under cursor
- `zc` / `zo` — Close / open fold under cursor
- `zC` / `zO` — Close / open all nested folds under cursor
- `zM` / `zR` — Close / open all folds in the file
- `zm` / `zr` — Fold one level more / less across the file

### Spell check

- `z=` — Show suggestions for the word under cursor; type the number and press Enter
- `zg` — Add the word under cursor to the dictionary (`zw` marks it as wrong)
- `zug` — Undo a `zg` addition
- `]s` / `[s` — Jump to next / previous misspelled word
- `<Space>us` — Toggle spell check (enabled by default)
