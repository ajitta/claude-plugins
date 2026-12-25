# ajitta's Claude Code plugins

A catalog of ajitta's plugins. It holds no plugin code. **Each plugin serves
itself from its own repository**, and that is the recommended way to install
it. This catalog lists them side by side and is a second route to the same
code.

## Plugins

| Plugin | What it does | Repository |
|---|---|---|
| `game-engagement-retention` | Reward-moment design and lifecycle retention for games and consumer interactive apps | [Game-Engagement-Retention-Skills](https://github.com/ajitta/Game-Engagement-Retention-Skills) |
| `unknowns` | One skill, `unknowns`, and the ten functions it runs, for what you, the AI, or neither of you knows yet, in any domain; called by the word unknowns | [know-your-unknowns](https://github.com/ajitta/know-your-unknowns) |
| `dia` | Thirteen reasoning-and-review skills, each with one purpose, plus `dia`, which calls them and, where independent agents are available, has a target criticised by several critics and their reports judged by a separate agent; a skill starts when its name starts the message | [dialectic-skills](https://github.com/ajitta/dialectic-skills) |
| `karpathy-regula` | Karpathy's coding guidelines (think before coding, keep it simple, make scoped changes, define verifiable goals), revised with dia-regula, plus rules from 0.3.0 that are not in the original (work out the outcome a request is for, bound a further change, call work complete only on a check); an unofficial adaptation | [karpathy-regula](https://github.com/ajitta/karpathy-regula) |
| `communicative-rationality` | Habermas's communicative rationality as a skill you call by name: replies state the purpose behind the request, separate fact from judgment, and test rules that affect others | [communicative-rationality](https://github.com/ajitta/communicative-rationality) |
| `claim-routing` | Four skills you call by name: a ledger of the claims an output makes, a contract before delegating work, an audit of a work report, and a consent check before a decision that affects others | [communicative-rationality](https://github.com/ajitta/communicative-rationality) |

## Install (recommended): straight from the plugin's repository

```
/plugin marketplace add ajitta/Game-Engagement-Retention-Skills
/plugin install game-engagement-retention@game-engagement-retention-skills
```

```
/plugin marketplace add ajitta/know-your-unknowns
/plugin install unknowns@know-your-unknowns
```

```
/plugin marketplace add ajitta/dialectic-skills
/plugin install dia@dialectic-skills
```

```
/plugin marketplace add ajitta/karpathy-regula
/plugin install karpathy-regula@karpathy-regula
```

```
/plugin marketplace add ajitta/communicative-rationality
/plugin install communicative-rationality@communicative-rationality
/plugin install claim-routing@communicative-rationality
```

The suffix after `@` is the marketplace name each repository declares, not the
owner.

## Install through this catalog

This route still works and is still maintained:

```
/plugin marketplace add ajitta/claude-plugins
/plugin install game-engagement-retention@ajitta
/plugin install unknowns@ajitta
/plugin install dia@ajitta
/plugin install karpathy-regula@ajitta
/plugin install communicative-rationality@ajitta
/plugin install claim-routing@ajitta
```

Both routes install the same code, from the plugin's own repository, at the
version its `plugin.json` declares. You do not need to switch if you already
installed through `@ajitta`. Installing the same plugin through both routes
gives you two copies of every skill, so pick one.

## Why explicit HTTPS URLs

Each entry gives a full `https://` git URL rather than the `owner/repo`
shorthand. `game-engagement-retention` is a `git-subdir` source with
`path: plugin`, because that repository serves the plugin from `plugin/` as of
3.3.0; `unknowns` is a `git-subdir` source with `path: plugins/unknowns`, the generated plugin folder in know-your-unknowns as of 0.10.0; `dia` is a `git-subdir` source with `path: plugins/dia`, the generated plugin folder in dialectic-skills. `communicative-rationality` and `claim-routing` are `git-subdir` sources with `path: plugins/communicative-rationality` and `path: plugins/claim-routing` in one repository. `karpathy-regula` is a `git-subdir` source with `path: plugins/karpathy-regula`. Claude Code clones shorthand sources over SSH by default,
which fails outright for anyone without a key configured. The marketplace itself
falls back to HTTPS, but a plugin install does not. Spelling the URL out keeps the
install working regardless of the reader's git setup.

## Renamed: `game-engagement-retention-skills` → `game-engagement-retention`

As of that plugin's 3.0.0, its `name` is `game-engagement-retention`. Claude Code
keys an installed copy on `name`, so a rename is a different plugin and no
`/plugin update` carries the old copy across. If you installed it before 3.0.0:

```
/plugin uninstall game-engagement-retention-skills@ajitta
/plugin marketplace update ajitta
/plugin install game-engagement-retention@ajitta
```

## Removed: `dia-panel`

`dia` 6.0.0 took its place: the skill `dia` now runs the critics and has their
reports judged. If you installed the old plugin from here:

```
/plugin uninstall dia-panel@ajitta
```

## Updating

`/plugin marketplace update ajitta` refreshes this catalog. Installing or
updating a plugin then fetches from that plugin's own repository, at the
version its `plugin.json` declares.

## License

MIT for this catalog. Each plugin carries its own license.
