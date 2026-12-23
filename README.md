<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/johnfoland/jumble/master/docs/logo-dark.svg">
  <img alt="jumble" src="https://raw.githubusercontent.com/johnfoland/jumble/master/docs/logo-light.svg" height="64">
</picture>

jumble generates random strings — passwords, tokens, test data — from the
command line or an interactive terminal UI. It draws from Python's `secrets`
module, so the output is fit for secrets.

## Install

jumble runs on macOS and Linux. Install it one of these ways; each gives you
the `jumble` command.

### Homebrew

```sh
brew install johnfoland/tap/jumble
```

The formula lives in the `johnfoland/tap` tap and brings its own Python.

### PyPI

```sh
uv tool install jumble-cli
```

This installs the `jumble-cli` package from PyPI (`jumble` is taken there)
into its own environment. It needs Python 3.11 or later;
`pipx install jumble-cli` works the same way.

### From a checkout

With [uv](https://docs.astral.sh/uv/), in a clone of this repository:

```sh
uv tool install .
```

## Usage

```sh
jumble                          # in a terminal, open the TUI (below)
jumble -c 1                     # one 16-character string of letters and digits
jumble | pbcopy                 # the same, piped: bare jumble prints when piped
jumble -n 32 -c 5               # five 32-character strings
jumble -s lower,digits -a       # lowercase and digits, without look-alikes
jumble -s lower -s symbols -e   # at least one lowercase letter and one symbol
jumble --custom 'ACGT' -n 40    # only the characters you give
jumble -s emoji-animals -n 4 -r # four different animals
jumble -s digits -n 4 -c 20 -u  # twenty different four-digit codes
jumble tui                      # open the TUI, as bare jumble does in a terminal
jumble -n 32 -s digits tui      # the same, starting from 32 digits
```

| Option | Effect |
|---|---|
| `-n`, `--length N` | characters per string (default 16) |
| `-c`, `--count N` | how many strings (default 1) |
| `-s`, `--charset NAME[,NAME…]` | sets to draw from; repeat or separate with commas |
| `--custom CHARS` | also draw from these characters, as one more set |
| `-a`, `--no-ambiguous` | leave out look-alikes: ``0 O o l 1 I \| ` ' " ; : . , -`` |
| `-e`, `--each` | at least one character from every chosen set |
| `-r`, `--no-repeat` | no character twice within a string |
| `-u`, `--unique` | no string twice in the output |
| `-o`, `--output FILE` | write to `FILE`, created or overwritten, instead of stdout; `-` means stdout |
| `--json` | write one JSON object instead of lines (below) |
| `--strength` | also print the alphabet size and bits per string to stderr |
| `--no-config` | ignore the settings file (below) |
| `--version` | print `jumble <version>` and exit |

With no `-s` and no `--custom`, and no characters chosen in the settings
file, jumble draws from `lower`, `upper`, and `digits`. A character that is
in more than one chosen set counts once, in the first set of the table below,
with `--custom` last; a choice left with no characters of its own is an
error. Each character is one Unicode code point, so `--custom` rejects
control and combining characters. Errors print
`jumble: error: …` and exit 2; a failed write, to an `-o` file or to stdout,
exits 1. When a pipe's reader stops early (`jumble -c 100000 | head -1`),
jumble exits 1 without a message.

jumble generates every string before writing any, so a failed run prints
nothing and leaves an existing `-o` file as it was. Output is UTF-8, on stdout
as in a file, whatever the terminal's locale.

`--json` writes the strings with the alphabet size, the strength in bits
(an upper bound with `-e`), and the settings the run used:

```console
$ jumble --json -n 8 -c 2 -s digits,lower
{
  "strings": [
    "k3x9q0ba",
    "7mz2wd4e"
  ],
  "alphabet_size": 36,
  "strength_bits": 41.4,
  "strength_is_bound": false,
  "settings": {
    "length": 8,
    "count": 2,
    "charsets": [
      "lower",
      "digits"
    ],
    "custom": "",
    "no_ambiguous": false,
    "each": false,
    "no_repeat": false,
    "unique": false
  }
}
```

Errors are never JSON.

`--strength` prints a line such as `62 characters · 95.3 bits per string` to
stderr once the output is written (`at most` before the bits with `-e`), so it
stays out of a pipe or `-o` file. `-o`, `--json`, and `--strength` don't go
with `tui`.

| Set | Characters | Size |
|---|---|---|
| `lower` | `a`–`z` | 26 |
| `upper` | `A`–`Z` | 26 |
| `digits` | `0`–`9` | 10 |
| `symbols` | all ASCII punctuation | 32 |
| `space` | the space character | 1 |
| `chess` | ♔…♟ | 12 |
| `cards` | the 52 standard playing cards 🂡…🃞 | 52 |
| `dice` | ⚀…⚅ | 6 |
| `emoji-faces` | 😀…🙏 | 80 |
| `emoji-animals` | 🐀…🐾 | 63 |
| `emoji-food` | 🍅…🍻 | 55 |
| `greek` | Α…Ω, α…ω | 48 |
| `cyrillic` | А…я | 64 |
| `latin-accented` | À…ÿ, without × and ÷ | 62 |
| `arrows` | ←…↙ | 10 |
| `math` | `±×÷∞≠≈≤≥√∑∏∫∂∆∇∈∉∩∪⊂⊃∀∃¬∧∨` | 26 |
| `currency` | `¢£¥€₹₽₩₪₺₿₫₱` | 12 |
| `box` | box drawing and block elements ─…▟ | 160 |

### Settings file

jumble starts from a TOML settings file, if there is one, at the first of:

- `$JUMBLE_CONFIG`, if set and not empty (a relative path is relative to the
  working directory);
- `$XDG_CONFIG_HOME/jumble/config.toml`, if that variable is an absolute path;
- `~/.config/jumble/config.toml`, on macOS too.

Its keys are the setting names `--json` shows, and every key is optional:

```toml
length = 24
count = 5
charsets = ["lower", "digits"]
custom = "!?"
no_ambiguous = true
each = true
no_repeat = false
unique = false
```

The command line overrides the file, and the file overrides the built-in
defaults. `-n` and `-c` win whenever they are given, even at their default
value (`-n 16` beats `length = 24`). A flag such as `-e` can only turn its
option on. Characters go as a whole: `-s` or `--custom` (even `--custom ''`)
replaces both the file's `charsets` and its `custom`, and a file with only
`custom = "abc"` draws from `abc` alone. `--no-config` ignores the file
entirely, so the run starts from the built-in defaults.

A broken file is an error that names the file and the key, such as
`jumble: error: /home/me/.config/jumble/config.toml: length: length must be at
least 1`, even when the command line overrides that key; fix the file or pass
`--no-config`. Rules that tie settings together are checked on the result
instead: `each = true` is fine in the file until `-n 2` asks for two
characters from three sets.

The TUI writes the file two ways. Its `d` key saves the controls as they
stand. Its `,` key opens a settings screen: a form with every setting,
filled from the file as the command line reads it with no options (the
built-in defaults where the file says nothing), and the file's path. Save
writes the form to the file and sets the TUI's controls to it; Cancel or
`escape` leaves both as they were. Either way, a save changes only the
values that differ and keeps the file's comments and layout. With no file
yet, it writes a commented template listing every key.

A broken file is repaired by saving over it: the settings screen opens on
the built-in defaults with the error in a toast, and Save drops unknown
keys, replaces bad values, and starts a file that isn't TOML at all over
from the template.

### The TUI

`jumble` typed alone in a terminal opens the generator there, and so does
`jumble tui`. When its input or output isn't a terminal (`jumble | pbcopy`,
`$(jumble)`, a script), bare `jumble` prints one string instead, and any
option at all (`jumble -c 1`) prints too. The TUI starts from the settings
file, like the command line, and options given before `tui` override it:
`jumble -n 32 -s digits tui` opens on 32-digit strings. A broken settings file
doesn't stop the TUI: it opens from the built-in defaults and those options,
with the error in a toast, and `d` or the settings screen saves over it. An
unknown set name is an error before the TUI opens; any other value it can't
use (`-n 0`) opens it with the banner showing, to fix there.

On the left are the controls: length and count, every character set in the
table above to check or uncheck, custom characters, and the four options (No
look-alikes, One from each set, No repeats, All unique). Under the sets, a
preview shows the characters of the set the list's cursor is on, all of them
as the set is defined, whatever the options say. On the right are the
strings, one per row. The header shows the alphabet size and strength for the
controls as they stand, updated as you change them. When the controls can't
produce strings, a banner under the header says why, with the same message the
command line would print, and the strength disappears until you fix them.
Changing a control leaves the strings alone; only a jumble replaces them. The
list shows the first 1000 strings and says how many more there are; copying all
and saving take every one.

The keys are listed in the footer:

| Key | Action |
|---|---|
| `g` | jumble a new batch with the current controls (not while the banner shows) |
| `c` | copy the string under the cursor |
| `a` | copy all strings, one per line |
| `s` | save all strings to a new file, `jumble-<epoch>-<count>.txt`, in the current directory |
| `d` | save the current controls as the defaults, in the settings file (not while the banner shows) |
| `,` | open the settings screen, to edit the settings file |
| `?` | open Help, with every set's characters and notes on the controls |
| `q` | quit |

Focus starts on the strings, so the keys work. In a text box, `enter`
jumbles (as `g` does) and returns to the strings, and `escape` returns without
jumbling. While the banner shows, `c`, `a`, and `s` use the last batch.

`?` opens Help even while the banner shows. It lists every named set's
characters, unfiltered as in the preview, then notes on the other controls.
Scroll with the arrow and page keys or the mouse wheel; `escape` or `?`
closes it. Opening and closing Help leaves the controls and strings alone,
and the main keys don't act while it's open. In a text box, `?` is typed
like any other character.

The settings screen shows the file's path in full, wrapped when it's long,
and keeps Save and Cancel in view: on a short terminal only the form
scrolls, and on a tall one the screen is only as tall as its contents. The
keys above don't act while it's open. In its text boxes `enter` saves, as
its Save button does. Save checks the form as the
banner would, and while it can't produce strings, saves nothing and says
why. A save doesn't jumble: the strings stay until the next `g`.

`s` never overwrites: if the file exists (a second save in the same second),
it saves nothing and says so. The file holds the same bytes as `jumble`'s
output: UTF-8, one string per line.

![The jumble TUI: controls on the left, ten strings on the right](https://raw.githubusercontent.com/johnfoland/jumble/master/docs/tui.svg)

## Development

```sh
uv sync
make check   # ruff format and lint, ty, pytest; what CI runs
make fix     # apply formatting and safe lint fixes
```

## License

MIT; see [LICENSE](https://github.com/johnfoland/jumble/blob/master/LICENSE).
