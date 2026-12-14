# Cheatsheets

Personal usage notes, keybindings, and answers to recurring questions for tools configured in this repo.

## Neovim (LazyVim)

### Open the file navigator drawer

Press `<Space>e` to open the file navigator. Press `<Space>E` to open it at the current working directory.

### Follow a local link in Markdown

Place the cursor on the link and press `gd` (marksman LSP). Works for `[text](other.md)`, `[text](other.md#section)`, and `[text](#heading)`.

- `gf` opens non-Markdown local files (e.g. `[script](../scripts/foo.py)`).
- `<C-o>` jumps back.
