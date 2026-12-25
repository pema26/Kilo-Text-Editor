# Kilo

Kilo is a single-file terminal text editor in C99. This implementation follows
all 184 steps of [Build Your Own Text Editor](https://viewsourcecode.org/snaptoken/kilo/).
It uses POSIX terminal and file interfaces and ANSI escape sequences, with no
external libraries.

## Build and run

Use a POSIX environment with a C99 compiler, Make and an ANSI-compatible
terminal at least three rows high. On Windows, run the commands inside WSL
or Cygwin. On Ubuntu, the `gcc` and `make` packages provide the build tools.

From the project directory, run:

```sh
make
./kilo
```

To open an existing file, pass its path:

```sh
./kilo kilo.c
```

To create a file, start with `./kilo`, type the text and press Ctrl-S. Enter
a filename and press Enter. Kilo saves each row with an LF line ending,
including the last row. Tabs stay in the file and display at eight-column
tab stops.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Arrow keys | Move the cursor. Left and Right cross line boundaries. |
| Home / End | Move to the beginning or end of the current line. |
| Page Up / Page Down | Move up or down a screen. |
| Enter | Insert a newline and split the line at the cursor. |
| Tab | Insert a tab. |
| Backspace / Ctrl-H | Delete the previous character or join with the previous line. |
| Delete | Delete the next character or join with the next line. |
| Ctrl-S | Save. For an unnamed buffer, enter a path or press Esc to cancel. |
| Ctrl-F | Search as you type. |
| Ctrl-L | Redraw the screen. |
| Ctrl-Q | Quit. With unsaved changes, press Ctrl-Q four times in succession to discard them. |

The status bar shows the filename, line count, modification indicator, file
type and current line. The bottom line displays prompts and messages.

## Search and highlighting

Search is case-sensitive. Kilo highlights the first match on each matching
line in blue. Use Down or Right to move to the next matching line and Up or
Left to move to the previous one. Search wraps at either end of the file.
Press Enter to keep the cursor at the match or Esc to restore the original
cursor and scroll position.

Files ending in `.c`, `.h` or `.cpp` use the tutorial's C highlighting rules.
Keywords are yellow, type names green, numbers red, quoted strings and
characters magenta, and single-line and multiline comments cyan.

## Attribution and licence

[Salvatore Sanfilippo (antirez)](https://github.com/antirez/kilo) wrote the
original Kilo. [snaptoken](https://viewsourcecode.org/snaptoken/kilo/) adapted
it for the tutorial. This project uses the
[step 184 source](https://github.com/snaptoken/kilo-src/blob/propagate-highlight/kilo.c)
with corrections for filename matching, empty rows and searches, scrolling
bounds, multiline comment propagation and error handling.

The code is distributed under the BSD 2-Clause licence. See [LICENSE](LICENSE)
for the copyright notice and terms.
