## Obtaining the files

Install [kitty](https://github.com/kovidgoyal/kitty) with your package manager:

```
# Arch Linux
$ sudo pacman -S kitty

# Ubuntu/Debian
$ sudo apt install kitty

# Fedora
$ sudo dnf install kitty
```

If you are running on Wayland, set the following environment variable:

```
KITTY_ENABLE_WAYLAND=1
```

Clone the repository into your ncmpcpp config folder and make `ncmpcpp-icat` and `ncmpcpp_cover_art.sh` executable: 
```
$ cd ~/.ncmpcpp
$ git clone https://github.com/ethanl88888/ncmpcpp-icat.git
$ cd ncmpcpp-icat
$ chmod +x ncmpcpp-icat ncmpcpp_cover_art.sh
```

## Configuration
Open your ncmpcpp config at `~/.ncmpcpp/config` and add this line: 
```toml
execute_on_song_change="~/.ncmpcpp/ncmpcpp-icat/ncmpcpp_cover_art.sh"
```

Open `ncmpcpp_cover_art.sh` and adjust the settings at the top of the script to suit to your setup:
| Setting | Description |
| --- | --- |
| `music_library` | Path to your mpd library |
| `fallback_image` | Path to fallback image in case of no cover found |
| `padding_top`, `padding_bottom`, `padding_right` | Padding of the cover image (measured in characters) |
| `max_width` | Cover art will not expand past this limit (measured in characters) |
| `reserved_playlist_cols` | Columns on the left that the cover image is not allowed to encroach on |
| `reserved_cols_in_percent` | If set to `"false"`, `reserved_playlist_cols` will be measured in *characters*, if set to `"true"`, it will be measured in *percent of window width* |
| `force_square="false"` | If set to `"false"`, cover art will be cropped horizontally when encroaching on `reserved_playlist_cols`; if set to `"true"`, it will downsize proportionally |
| `square_alignment` | Specifies the vertical alignment of the cover art if downsized by `force_square`. Can be `"top"`, `"center"` or "`bottom`". |
| `left_aligned` | If set to `"true"`, the album art will be left-aligned. This requires ncmpcpp config tweaks, see [Left-aligned album art](https://github.com/ethanl88888/ncmpcpp-icat/wiki/Setup#left-aligned-album-art) |


Set `padding-top` and `padding-bottom` in accordance with the UI elements you have enabled.

`reserved_playlist_cols` is the number of columns you want to protect from the cover image such that it will not be covered by it. [The cover image will be truncated so as not to cover that area](https://github.com/ethanl88888/ncmpcpp-icat/blob/master/img/truncate_reserved_cols.gif).

![ncmpcpp-icat settings](https://github.com/ethanl88888/ncmpcpp-icat/blob/master/img/settings_explained.png)

## Right-aligned album art

For the default right-aligned art, we need to do some formatting work on the ncmpcpp songlist.

### Classic display mode

Use no right-aligned element, or only song length. Set `padding-right` to at least `4` if you use right-aligned song length. Example `~/.ncmpcpp/config`:
```toml
playlist_display_mode = "classic"
# Example playlist formatting with no right-aligned element.
# Tips:
# - $/r stops color-reversing at that point for currently-selected item.
# - |{%f} falls back to displaying file-name if tags are not found.
# More info: https://github.com/ncmpcpp/ncmpcpp/blob/master/doc/config#L124
song_list_format = "$6{%a »$4 %t$/r$R}|{%f}"

# Alternative with only song length right-aligned
# song_list_format = "$6{%a »$4 %t $R$l}|{%f}"
```

### Columns display mode

If you use the default [ncmpcpp columns mode](img/https://github.com/ethanl88888/ncmpcpp-icat/blob/master/img/ueberzug_columns_mode.gif), make sure the columns' total width in `~/.ncmpcpp/config` is significantly inferior to 100% and that the last column is song length `{l}`. In this example, the total is `(25)` + `(35)` + `(5)` = 65%.

```toml
playlist_display_mode = "columns"
song_columns_list_format = "(25)[6]{a} (35)[4]{t} (5)[2]{l}"
# Formatting: (%)[Color]{element shortname}
# More info: https://github.com/ncmpcpp/ncmpcpp/blob/master/doc/config#L124
```

 In `ncmpcpp_cover_art.sh` settings, set `reserved_cols_in_percent` to `"true"` and `reserved_playlist_cols` to at least 5 percentage points above the total of your ncmpcpp columns.

```toml
reserved_playlist_cols=75
reserved_cols_in_percent="true"
```
## Left-aligned album art

Displaying album art on the left side doesn't require any special playlist formatting, but we still need to be crafty. Start by setting `left_aligned` to `"true"` in `ncmpcpp_cover_art`. You may now also specify a `padding_left` value. Now set `max_width` to (for example) 30. `max_width` automatically becomes a *percent* value when left-aligned.

The hack is now to create a 30%-sized, empty ncmpcpp split on the left side such that alignment remains consistent at any size and that every menu remains usable. This is achieved by including the following in `~/.ncmpcpp/config`:

```ini
visualizer_look = "  "           # First we make the visualizer invisible
startup_screen = visualizer      # Next we make the left pane open on the empty visualizer
startup_slave_screen = playlist  # The right pane is the usual playlist view
startup_slave_screen_focus = yes # We focus the right pane on ncmpcpp startup
locked_screen_width_part = 30    # We make the empty pane occupy 30% width, just like the cover art
```

## Running `ncmpcpp-icat`

Simply run `ncmpcpp-icat` to open ncmpcpp with album art enabled.
```
$ ~/.ncmpcpp/ncmpcpp-icat/ncmpcpp-icat
``` 
You may move or symlink it somewhere in your $PATH such that using its full path is unneeded. For example:
```
$ ln -s ~/.ncmpcpp/ncmpcpp-icat/ncmpcpp-icat ~/.local/bin/
$ ncmpcpp-icat
```
