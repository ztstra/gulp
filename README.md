# gulp

window swallowing for niri.

```
gulp mpv video.mkv
gulp cargo run --release
gulp -w zathura doc.pdf
```

needs niri and jq.

## modes

- `-t` (default): the window gets pulled into the terminal's column and the column goes tabbed
- `-w`: the terminal moves to the empty workspace at the bottom and comes back after

`GULP_MODE=ws` makes `-w` the default.

## env

- `GULP_MODE`: `tab` or `ws`
- `GULP_TIMEOUT`: seconds to accept any new window before only accepting windows from the launched process (default 10)
- `GULP_DEBUG=1`: print what it's doing

## install

install jq if you don't have it:

```
sudo pacman -S jq      # arch
sudo apt install jq    # debian/ubuntu
sudo dnf install jq    # fedora
```

then:

```
git clone https://github.com/ztstra/gulp.git
cd gulp
install -Dm755 gulp ~/.local/bin/gulp
```

or without cloning:

```
curl -fsSL https://raw.githubusercontent.com/ztstra/gulp/main/gulp -o ~/.local/bin/gulp --create-dirs
chmod +x ~/.local/bin/gulp
```

`~/.local/bin` has to be in your `PATH`. if `gulp` isn't found after installing, add it:

```
export PATH="$HOME/.local/bin:$PATH"          # bash/zsh, put in ~/.bashrc or ~/.zshrc
fish_add_path ~/.local/bin                    # fish
```
