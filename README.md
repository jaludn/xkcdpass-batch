# xkcdpass-batch

A small Bash utility that generates batches of XKCD-style passphrases: six
random words with randomized letter case, separated by hyphens, plus one
randomly positioned numeric digit.

Written by Steven Friese. Combines Bash orchestration, the existing `xkcdpass`
word generator, and Python's `secrets` module for digit and position selection.

## Features

- Generates ten passphrases by default, or a requested batch size.
- Uses six words per passphrase and randomizes letter case through `xkcdpass`.
- Inserts one digit from `0` through `9` as a separate hyphen-delimited element.
- Selects the digit and its insertion position using Python's `secrets` module.
- Prints one passphrase per line, suitable for terminal use or shell pipelines.
- Runs locally without a web service, account, or network request by this script.

## Output format

Each line contains six words, one standalone digit, and six hyphens. The digit
is placed after a randomly selected word: between words or after the final
word. It is never placed before the first word or inside a word.

Illustrative examples only; **do not use these published examples as passwords**:

```text
Maple-rIVER-7-lantern-Pebble-orBIT-canvas
Harbor-cloud-Meadow-silver-cACTUS-window-3
```

The six possible insertion positions are equally likely. Random case does not
guarantee a particular uppercase/lowercase mix. Word selection, word lengths,
wordlist, and case behavior otherwise follow the installed `xkcdpass` defaults.
An alphabetic-word filter excludes entries such as `t-shirt`, whose internal
hyphens would otherwise be mistaken for element separators.

## Requirements

- Bash (not plain POSIX `sh`).
- Python 3.6 or later, including its standard-library `secrets` module.
- [`xkcdpass`](https://pypi.org/project/xkcdpass/) available on `PATH`.

Intended for Linux and Windows Subsystem for Linux (WSL). Requires an installed
WSL Linux distribution when used on Windows; it does not run directly in
PowerShell or Command Prompt.

## Installation

On Ubuntu, Debian, or an Ubuntu-based WSL distribution, install dependencies:

```bash
sudo apt update
sudo apt install bash python3 xkcdpass
```

From a local checkout of this repository, install the script for your user:

```bash
install -Dm755 xkcdpass-batch "$HOME/.local/bin/xkcdpass-batch"
```

Ensure `$HOME/.local/bin` is on your `PATH`. To try the script directly without
installing it, run `bash ./xkcdpass-batch` from the repository directory.

## Usage

```text
xkcdpass-batch [COUNT]
```

`COUNT` is an optional positive decimal integer. Omitting it generates ten
passphrases. Examples:

```bash
# Generate ten passphrases.
xkcdpass-batch

# Generate one passphrase.
xkcdpass-batch 1

# Generate twenty-five passphrases.
xkcdpass-batch 25
```

Output goes to standard output; command errors go to standard error. Generated
passphrases are not saved by the script. Your terminal, pipeline, or calling
application may retain output.

## How it works

1. Bash reads the optional count, defaulting to `10`.
2. For each passphrase, it invokes
   `xkcdpass -n 6 -d '-' --valid-chars '[a-z]' --case random`.
3. The result is passed to Python in a process-local `PASSWORD` environment
   variable. It is treated as data, never embedded in executable Python code.
4. Python splits the words at hyphens and chooses a digit with
   `secrets.randbelow(10)`.
5. Python chooses one of the six positions after a word with
   `secrets.randbelow(len(parts)) + 1`, inserts the digit, and prints the result.

The script uses `set -euo pipefail` to stop on command failures and unset
variables. A failure can leave a partially generated batch on standard output;
generation is not an all-or-nothing operation.

## Limitations and password handling

- This is a small wrapper around `xkcdpass`, not a password manager or a new
  password-generation algorithm. Word randomness comes from `xkcdpass`;
  digit and position randomness come from `secrets`.
- The extra digit provides 60 possible digit/position combinations for a fixed
  six-word sequence, approximately 5.9 additional bits. Overall strength depends
  on word selection and the upstream generator; the script does not calculate it.
- A destination may impose length or character restrictions that reject output.
- Counts are evaluated using Bash arithmetic and are not validated. Use positive
  decimal integers without leading zeroes. Zero or negative values produce no
  output; malformed values may fail. Extra arguments are ignored.
- There are no `--help`, word-count, delimiter, or case options in this wrapper.
  To change these defaults, edit the `xkcdpass` invocation in the script.
- It launches one `xkcdpass` process and one Python process per passphrase;
  it is intended for small interactive batches rather than bulk generation.
- Generated values briefly exist in process memory, a child-process environment,
  and terminal output. Keep real passphrases out of public repositories, logs,
  screenshots, and demonstrations; store chosen values in a password manager.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `xkcdpass: command not found` | Install `xkcdpass` and check that it is on `PATH`. |
| `python3: command not found` | Install Python 3. |
| Permission denied | Use the installation command above, or run `bash ./xkcdpass-batch`. |
| Arithmetic error or no output | Supply a positive decimal count such as `1`, `10`, or `25`. |
| Unexpected shell errors | Run with Bash, not `sh`. |

## Project scope

This repository demonstrates a focused command-line utility: Bash/Python
integration, reuse of an existing tool, cryptographic random selection, and
documented behavior. The source is commented throughout.

## Acknowledgments

- [XKCD: Password Strength](https://xkcd.com/936/), the inspiration for this style
  of passphrase.
- [xkcdpass / XKCD-password-generator](https://github.com/redacted/XKCD-password-generator),
  the upstream word generator, distributed under its own BSD license.
- [Python `secrets`](https://docs.python.org/3/library/secrets.html), used for digit
  and position selection.

## License

No project license has been selected yet. Public visibility alone does not grant
permission to reuse or redistribute this wrapper. Upstream dependencies retain
their own licenses.
