# ghf

How many lines of code, tests, comments and docs a repository has, and which of its tests are useless. Written in [Blood](https://blood-lang.org).

    ghf BurntSushi/ripgrep            # line counts, and tests that look useless
    ghf BurntSushi/ripgrep -n 20      # what the last 20 commits changed
    ghf . v1.0..v2.0                  # what changed between two points, in a local folder
    ghf . --tests                     # every test that looks useless, with its location

The total is what a person or an agent would read: code, tests, comments, docs, examples and config, without blank lines. Vendored and generated files, fixtures and bulk data such as SVG and CSV are listed apart and left out of it.

A test looks useless when nothing can make it run, it is empty, it always passes, it asserts nothing (even through its helpers), or it copies a test beside it. ghf reads code without running it, so check a test before you delete it.

Linux binaries for x86_64 and aarch64 (glibc 2.35+) are on the [releases page](https://github.com/OneNoted/ghf/releases). ghf needs `git`, and `curl` for GitHub repositories. MIT licensed.
