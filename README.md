# Cycles IQ Developer API Skill

A free skill for developers: it teaches an AI coding agent to write code against the
[Cycles IQ API](https://api.cyclesiq.com/specs/index.html?url=/apidocs/v1/swagger.json). It holds the routes with
their parameters and answers, the API key and the limits, examples in curl, Python, JavaScript and C#, and how to
read every result: dominant cycles, the cycle spectrum, DSP filters and CRSI, consensus scores, stored datasets. The
reading rules come from the book *Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them* by Lars
von Thienen, with eight of its chapters in short form. The answers are measurements, not investment advice.

To analyse a series in a chat, use the [Cycles IQ plugin](https://github.com/cyclesiq/cycles-iq-plugin) for Claude,
or the connector (see [MCP](#mcp)). This skill is for your own code.

The skill is plain Markdown (`skills/cycle-api/SKILL.md` plus references), so any agent that
loads skill files can use it. It installs directly as a Claude Code plugin.

## Install (Claude Code)

```
/plugin marketplace add cyclesiq/cycle-api-skill
/plugin install cycle-api@cycle-api-skill
```

Or for a team, in `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "cycle-api-skill": {
      "source": { "source": "github", "repo": "cyclesiq/cycle-api-skill" }
    }
  },
  "enabledPlugins": {
    "cycle-api@cycle-api-skill": true
  }
}
```

## You need an account and a key

Every call needs a Cycles IQ account. Sign up free at app.cyclesiq.com: a new account starts with a
14-day trial and then continues on the Free plan, which covers the analyses of your own data except the
consensus score, and 3 stored datasets. Confirm your e-mail address, create a key on the API page of the app (FSC
members connect their membership on the same page) and send it in the `X-API-Key` header.

## MCP

The same analyses are an MCP server at `https://api.cyclesiq.com/mcp`, for your own data. Add it as a
connector in Claude or ChatGPT and sign in with your Cycles IQ account (you can sign up right there),
or connect with a key:

```
claude mcp add --transport http cycles-iq https://api.cyclesiq.com/mcp --header "X-API-Key: <key>"
```

## What's inside

```
skills/cycle-api/
├── SKILL.md                     supplying data, plans, endpoint map, workflows, reading the results, pitfalls
└── references/
    ├── endpoints.md             every public endpoint: parameters, body, answer, when to use it
    ├── request-examples.md      curl, Python, JavaScript and C#, with rate-limit handling
    ├── phase-guide.md           phase strings, phase scores, average vs current groups
    ├── consensus-guide.md       the Cycle Consensus score and how to read it
    ├── crsi-signals.md          how the API derives crsiScore / crsiSignal
    └── book/                    the rules of the book in eight short chapters
```

## Bring your own data

The API analyses your own series. Send the values with each call, or store them once and name them:

```
PUT  /api/datasets/MYSERIES                          [{"dateUnix": 1758672000, "close": 101.2}, ...]
POST /api/cycles/CycleScanner?datasetid=MYSERIES     (no body)
```

## Building cycle applications

This skill covers the API. Charting, dashboards, composite cycle reconstruction and
continuous scoring methods live in the companion **cycle-tools** skill set.

## License

MIT, see `LICENSE`. The chapters in `skills/cycle-api/references/book/` are licensed under CC BY 4.0, see
`LICENSE-CONTENT.md`.
