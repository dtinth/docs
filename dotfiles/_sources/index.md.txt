# dotfiles

My personal shell setup: [Fish](https://fishshell.com/), [Starship](https://starship.rs/), [fzf](https://github.com/junegunn/fzf), and friends, bootstrapped using [mise dotfiles](https://mise.jdx.dev/dotfiles.html). The source is on [GitHub](https://github.com/dtinth/dotfiles).

```{toctree}
:maxdepth: 2

abbr
testing
```

## Installing

```sh
git clone https://github.com/dtinth/dotfiles.git ~/dotfiles && cd ~/dotfiles && ./install && chsh -s `which fish`
```

## My shell setup

My shell setup is [continually tested](https://github.com/dtinth/dotfiles/blob/main/example-updater/test.js) using [shell-tester](https://docs.dt.in.th/shell-tester/index.html) on [GitHub Actions](https://github.com/dtinth/dotfiles/blob/main/.github/workflows/test.yml). The example images you see on this page are [generated from the test output](https://github.com/dtinth/dotfiles/blob/main/example-updater/update.js). Click on each image to see a text representation of the image.

[![Running the example updater](https://github.com/dtinth/dotfiles/raw/main/examples/example-updater.png)](https://github.com/dtinth/dotfiles/raw/main/examples/example-updater.txt)

### Shell prompt (Starship)

The [Fish Shell](https://fishshell.com/) prompt is powered by [Starship](https://starship.rs/).

[![Shell prompt](https://github.com/dtinth/dotfiles/raw/main/examples/basic.png)](https://github.com/dtinth/dotfiles/raw/main/examples/basic.txt)

### Fuzzy finder (fzf)

[fzf](https://github.com/junegunn/fzf) provides a fuzzy finder for the shell. Activate by pressing {kbd}`Ctrl+R`.

[![fzf history search](https://github.com/dtinth/dotfiles/raw/main/examples/fzf.png)](https://github.com/dtinth/dotfiles/raw/main/examples/fzf.txt)

## Updating

Running the {index}`update_dotfiles` command in the Fish shell will update all dotfiles from the GitHub repository.

[![Running update_dotfiles](https://github.com/dtinth/dotfiles/raw/main/examples/update_dotfiles.png)](https://github.com/dtinth/dotfiles/raw/main/examples/update_dotfiles.txt)
