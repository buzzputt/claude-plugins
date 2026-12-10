# claude-plugins

A small Claude Code plugin marketplace. Each skill is its own plugin, so you can install just the ones you want.

## Install

Add the marketplace once:

```
/plugin marketplace add buzzputt/claude-plugins
```

Then install any plugin:

```
/plugin install pinpoint@buzzputt-plugins
```

## Plugins

| Plugin | What it does | How to use it |
|---|---|---|
| `pinpoint` | Asks a few short questions to find out what you really want before starting. | `/pinpoint <your request>` (command only) |
| `image-studio` | Runs a whole image generation or editing session for the model you use: copy-ready prompts, reviews of each result, save points, all tracked in a YAML file. | `/image-studio <idea>` (command only) |
| `googly` | Turns your question into better searches, skips junk domains, and tells you how solid the answer is. | `/googly <your question>` (command only) |
| `osu-pattern-lab` | Builds a personal osu!standard pattern library from your beatmaps and suggests patterns from a plain-language vibe. | `/osu-pattern-lab`, with beatmaps attached or a vibe described (command only) |

## Layout

```
.
├── .claude-plugin/
│   └── marketplace.json      the list of plugins
├── pinpoint/
│   └── SKILL.md
├── image-studio/
│   ├── SKILL.md
│   ├── assets/
│   │   └── session-template.yaml
│   ├── references/
│   │   └── models.md
│   └── evals/                test cases
├── googly/
│   ├── SKILL.md
│   └── blocklist.txt
├── osu-pattern-lab/
│   ├── SKILL.md
│   ├── references/
│   │   ├── schema.md
│   │   └── vibe-to-features.md
│   └── scripts/
│       ├── card.py
│       ├── ingest.py
│       ├── library.py
│       ├── mutate.py
│       ├── osu_lib.py
│       └── search.py
├── LICENSE
└── README.md
```

## License

[MIT](LICENSE)
