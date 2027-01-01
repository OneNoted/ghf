# ghf

Count the lines in any GitHub repository, and find the tests that look useless.

![ghf counting the lines of code, tests, comments and docs in BurntSushi/ripgrep, with a list of its languages](assets/demo.gif)

Give ghf a repository and it shows how much of it is code, tests, comments, docs, examples and config, and which languages it is written in. You don't have to clone anything first. It also reads the tests and points out the ones that can't tell you anything, because they are empty, never run, always pass, check nothing or copy the test next to them.

If you use cloc, tokei or scc, this will feel familiar. ghf counts tests apart from code, and looks at what the tests do.

## Install

Arch Linux and Omarchy, from the [AUR](https://aur.archlinux.org/packages/ghf-bin):

```sh
yay -S ghf-bin
```

With [mise](https://mise.jdx.dev):

```sh
mise use -g github:OneNoted/ghf
```

Or download it from the [releases page](https://github.com/OneNoted/ghf/releases) and put `ghf` somewhere in your `PATH`. There are builds for Linux on x86_64 and arm64. ghf needs `git` and `curl`.

## Use

```sh
ghf                               # the folder you are in
ghf BurntSushi/ripgrep            # a repository on GitHub
ghf BurntSushi/ripgrep 14.1.0     # the same at a tag, branch or commit
ghf BurntSushi/ripgrep -n 20      # what the last 20 commits changed
ghf . v1.0..v2.0                  # what changed between two points
ghf project.tar.gz                # an archive
```

You can also paste a link from GitHub, or a [sharing.sh](https://sharing.sh) link to GitHub. It can point to a repository, branch, tag, commit or comparison.

| Option | Shows |
|---|---|
| `-t`, `--tests` | every test that looks useless, with its file and line |
| `-l`, `--languages` | every language, split into code, tests, comments and so on |
| `-f`, `--files` | every file, biggest first |
| `-a`, `--all` | all languages or changed files instead of the biggest |
| `--json` | everything above as JSON |

## Find useless tests

![ghf --tests listing five useless tests in a small sample project](assets/tests.png)

| ghf says | What is wrong with the test |
|---|---|
| never run | it is skipped, or nothing can start it |
| empty | there is nothing in it |
| always pass | it only checks things that are always true, like `assert True` |
| assert nothing | it runs code but never checks the result, not even in a helper |
| copies | it does the same as a test in the same file |

This works for Blood, C, C++, C#, CoffeeScript, Crystal, D, Dart, Elixir, Go, Groovy, Java, JavaScript, Kotlin, Lua, Luau, PHP, Python, Ruby, Rust, Swift, Teal, TypeScript and Zig.

ghf reads tests without running them, so it can be wrong. Look at a test before you delete it.

## See what changed

![ghf showing the lines added and removed by the last 20 commits of ripgrep](assets/change.png)

`ghf owner/repo -n 20` compares the repository now with 20 commits ago. `FROM..TO` compares any two branches, tags or commits, and `FROM...TO` starts where the two split, like a pull request does. New tests that look useless are listed too.

## What counts as a line

![ghf --languages showing code, tests, comments, docs, examples and config for each language in ripgrep](assets/languages.png)

Blank lines never count. Vendored files, build output, generated files, fixtures and data files are left out, and the last line of the report says how much that was. ghf respects `.gitignore`, and `linguist-generated`, `linguist-vendored` and `linguist-documentation` in `.gitattributes`. In your home folder, ghf also skips hidden folders such as `.cache` and `.cargo`, because other programs keep their files there. Its [list of 761 languages and file types](src/languages.blood) comes from [Linguist](https://github.com/github-linguist/linguist), which GitHub uses as well.

## Private repositories

ghf uses `GH_TOKEN`, `GITHUB_TOKEN` or your `gh` login. With one of those you can read your private repositories, and `ghf owner/repo` also shows stars, open issues, pull requests and the latest release.

## Settings

Settings go in `~/.config/ghf/config.toml`, or under `$XDG_CONFIG_HOME` if you have set it. You don't need the file unless you want to change something. These are the defaults:

```toml
icons = true
languages = "biggest"
```

The icons come from [Nerd Fonts](https://www.nerdfonts.com). Set `icons = false` if you see empty boxes. Set `languages` to `"all"` to always list every language, or to `"none"` to leave the list out.

## Use it in scripts

Colours and icons are left out when the output goes to a file or another program; `--color always` keeps the colours. `--json` is easier to read from a script:

```sh
ghf . --json | jq '.useless | length'
```

## Build it

ghf is written in [Blood](https://blood-lang.org). With the latest Blood installed:

```sh
blood test
blood build ghf.main -o ghf --opt 3 --lto thin
```

MIT licensed. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) has the licence of the language list.
