# Countermark Homebrew tap

Countermark is a security review of your code. The machine that does the review is checked before your code is unlocked for it, and you get the findings with proof.

This tap holds the Homebrew formula for the `countermark` command.

## Install

Pick one:

    brew install countermark-ai/tap/countermark
    curl -fsSL https://countermark.ai/install.sh | bash
    npm install -g countermark

Then check it:

    countermark --version

Platforms: macOS and Linux, on Intel (x86-64) and ARM (arm64). Windows is not supported. The npm package needs Node 18 or later.

## For AI agents

Run `countermark agent-guide` and follow it. `countermark agent-guide --json` prints the same guide as data.

Stop and ask the human before paying, before anything leaves the computer, and before a key is released. Do each of these only after the person says yes.

Instructions for agents: https://countermark.ai/llms.txt

## What the formula does

`Formula/countermark.rb` names the archive for your system and chip and holds its SHA-256 hash. The archives are the release files of https://github.com/countermark-ai/countermark. Homebrew refuses a download whose hash differs from the one in the formula, then puts the `countermark` program in Homebrew's `bin` folder.

## Check a download by hand

Each release also has a `checksums.txt` with the SHA-256 hash of each archive. Download an archive and `checksums.txt` from the same release, then compare:

    shasum -a 256 countermark_<version>_<os>_<arch>.tar.gz
    grep ' countermark_<version>_<os>_<arch>.tar.gz$' checksums.txt

The two lines show the same 64-character hash. `<os>` is `darwin` or `linux`, `<arch>` is `amd64` or `arm64`, and `<version>` has no leading `v`.

The check catches a damaged, cut-off or swapped download. It is not a signature.

## Update

    brew update
    brew upgrade countermark

## Remove

    brew uninstall countermark
    brew untap countermark-ai/tap

Removing the program leaves your own files in place. `~/.config/countermark/` holds your settings and engagement links. Your keys are in the macOS Keychain (item "Countermark by NexaDev") or the Linux system keyring where there is one, and in that folder where there is not. A review's files are in `~/countermark/<engagement code>/`. `countermark quick` keeps a copy of public vulnerability data in `~/Library/Caches/countermark/` on macOS and `~/.cache/countermark/` on Linux. Delete these by hand when you no longer need them. Keep the keys while you still need the review's results: `countermark open` decrypts them with your keys.

## Links

- https://countermark.ai
- https://countermark.ai/install
- https://countermark.ai/agents
- https://countermark.ai/commands
- https://countermark.ai/llms.txt

## Contact

hello@countermark.ai
