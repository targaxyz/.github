# Contributing

Thanks for helping. These notes apply to every open-source Targa repository: the
tools against spam, scams and abuse (`targa-unmask`, `targa-lookalike`, `targa-links`
and the ones that follow), each in Rust (`-rs`), Python (`-py`) and JavaScript (`-js`).

## Reporting a problem

Open an issue in the repository of the tool and language you use. The most useful
reports have:

- the input (a string, a profile, an image) that gave the wrong answer,
- what you got and what you expected,
- the package version.

A missed trick or a false alarm is a bug like any other; a short example is enough.

Security problems go through the private form in [SECURITY.md](SECURITY.md), not a
public issue.

## Changing code

1. Fork the repository and make a branch.
2. Add a test that fails without your change. Each tool keeps shared test cases that
   every language must pass, so a change in behaviour needs a matching case.
3. Run the repository's checks (its README says how; they are the same ones CI runs).
4. Open a pull request that says what changes for someone using the tool.

Keep a pull request to one thing. Behaviour should stay the same in all three
languages: if you change one, say so in the pull request and we will carry it to the
others, or open matching pull requests yourself.

## Good first contributions

- Rules that live in data files: a new language's number words, a messenger app's
  link format, a look-alike character the tool misses.
- An example for a framework you use.
- A clearer sentence in the docs.

## What we keep out

- New runtime dependencies in the text tools, unless there is no other way.
- Anything that sends data over the network. The tools run where you run them.
- Rules that only make sense for one platform, in the core of a tool. Those belong in
  an adapter.

## Licence

The tools are MIT-licensed. By contributing you agree that your work is released
under the same licence.
