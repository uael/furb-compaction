# furb-compaction

The compaction of [furb](https://github.com/uael/furb). It moves a chain to a new chain that holds only the work that
it still needs, before the model runs out of room. The work, the open prompts and the names of the chain go on there.

furb carries this kit and turns it on by default, so you install nothing to use it.

- `compacted()` and `fitted()` watch each chain. When a chain fills 60 percent of the window of its model, the model
  chooses what to keep and writes a summary of the rest.
- `await condense()` does the same at once.
- `compact()` keeps the last text of each file and the last 8 replies, and asks no model.
- `clear()` starts the chain again from its setup.

[`compaction.pyi`](compaction.pyi) is the contract: it says each function and each setting.

## Change its settings

Write a kit of your own that gives a new value to `SHARE`, `AGAIN`, `IDLE`, `IDLE_TOKENS`, `FILTERS` or `BRIEF`, and
name each one under `replaces` in its manifest. [The guide of the kits](https://github.com/uael/furb/blob/main/docs/skills.md)
shows how.

## Run another version

Clone this repository, change it, and give its folder in `.furb/config.json` of your project. It then plays in place of
the one that furb carries:

```json
{ "skills": { "compaction": "path/to/furb-compaction" } }
```

## Test a change

The suite runs in a clone of furb, on the engine and the helpers of furb. Commit your change, then run these commands
in the clone of furb:

```sh
rm -r .agents/skills/compaction && mkdir .agents/skills/compaction
git -C path/to/furb-compaction archive HEAD | tar -x -C .agents/skills/compaction
cargo xtask test python -- .agents/skills/compaction --no-cov
```

Each sentence of `compaction.pyi` has one test in `test/`, whose docstring is that sentence. The workflow of this
repository runs the same suite on the commit of furb that `FURB` names there.

## Give a change to furb

furb carries a copy of this repository at one commit. After a change lands here, name its commit in
[`.agents/skills/pins.toml`](https://github.com/uael/furb/blob/main/.agents/skills/pins.toml) of furb, and run
`cargo xtask pins --fetch` there.

## License

[AGPL-3.0-only](LICENSE), as furb.
