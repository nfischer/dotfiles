# Dotfiles

These are my dotfiles. There are many like them, but these ones are mine.

If you like this, check out my [vim
config](https://github.com/nfischer/vimfiles)!

Feel free to use what you like.

## Ptyxis terminal configuration

Theme: https://github.com/nfischer/one-gnome-terminal

Custom link configuration (if this text gets printed in the terminal, Ptyxis
will automatically linkify it):

| Service | Regex Pattern | Target URL |
| --- | --- | --- |
| Chromium bug tracker | `\bcrbug(?:\.com)?/(\d+)` | https://crbug.com/$1 |
| Chromium code review | `\bcrrev(?:\.com)?/c/(\d+)` | https://crrev.com/c/$1 |
| GitHub issues & PRs | `\b([a-zA-Z0-9-]+)/([a-zA-Z0-9._-]+)#(\d+)` | https://github.com/$1/$2/issues/$3 |
