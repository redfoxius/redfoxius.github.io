---
title: Wolf Host
summary: A browser turn-based tactical RPG set in an alternative-history Cossack Sich. Grid battles with action points, a hero who grows between the magic of the kharakternyks and the gunpowder of the gunners, dungeons and a shared steppe. Every rule runs on an authoritative Go server.
group: product
status: Live at wolfhost.online, in active development
stack: [Go, PostgreSQL, WebSocket, Protobuf, TypeScript, Preact, PixiJS, Prometheus, Grafana]
links:
  - { label: Play at wolfhost.online, href: "https://wolfhost.online" }
order: 4
---

## The idea

*Vovcha Sich* (Wolf Host) is the kind of browser RPG I loved playing: one hero, levels and skills,
turn-based battles on a grid with obstacles, cover and action points. The setting is the Cossack
Sich with a twist. Every player is a Cossack, and the magic–technology axis is two paths rather than
two factions: the kharakternyk with charms, wards and shapeshifting, and the gunner whose guns start
in the real 17th century and drift into alternative history as levels grow. The legend provides the
counter-play itself: a kharakternyk can only be killed by a silver bullet, so the gunner gets an
anti-magic round.

The game is in Ukrainian and English and plays on a phone or a computer. There is no monetization
by design: the economy is balanced on one in-game currency first.

## Where it is now

The pilot is complete and development has moved on to the world around it, one two-week stage at a
time. Stages 0 to 18 are done:

- sign-in with Google, Discord or Twitch, one hero per account, three classes, five attributes and
  skills for both paths;
- turn-based battles with line of sight, cover, firearms with ammunition and misfires, spells and
  four enemy AI profiles;
- the Sich as a fortress of squares and buildings, a hospital and a market, a shared steppe split
  into sectors with enemies that get stronger with distance;
- a procedurally generated three-floor barrow under fog of war, with ambushes, chests, retreat from
  battle, and death that takes half of the run's loot;
- a stash and a treasury, mastery that grows from using a weapon or spell, quests, chat channels,
  presence, reports and moderation.

The road to the first full release (professions, crafting, player trading, PvP, more dungeons up
to level 25) is planned as roughly twenty more stages.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI["Panels<br/>Preact"]
    FIELD["Battle field<br/>PixiJS"]
    HINTS["Light rules copy<br/>reach, sight, odds"]
  end
  subgraph Server["One Go binary"]
    GW["WebSocket gateway<br/>auth, rate limits"]
    BATTLE["Battle engine<br/>deterministic, seeded"]
    WORLD["World, chat,<br/>economy, quests"]
  end
  ADMIN["Admin panel<br/>tailnet only"]
  PG[("PostgreSQL")]
  PROM["Prometheus, Grafana"]

  UI -- Protobuf over WebSocket --> GW
  FIELD --- HINTS
  GW --> BATTLE
  GW --> WORLD
  BATTLE --> PG
  WORLD --> PG
  ADMIN --> Server
  Server --> PROM
```

The client is a static TypeScript site: PixiJS draws the field and Preact draws the panels. All
rules and state live in a modular Go monolith with PostgreSQL as the single source of truth. Client
and server speak Protobuf over WebSocket, with Go and TypeScript code generated from one schema.

## Decisions worth explaining

### One authority for the rules

An offline prototype with a full TypeScript rules engine would have had to be rewritten in Go as
soon as other players, trading and PvP arrived, so the server was there from the first stage. The
client keeps only a light copy of the geometry (reachable cells, line of sight, hit chance) to show
previews, using the same formulas and shared reference vectors. Damage, hits, enemy AI and loot are
decided only on the server, and the random seed never leaves it.

### Battles as a log of commands

The battle core is pure functions over immutable state with a seeded random generator inside it.
Every accepted command is written to the battle's log before its events go out, together with
snapshots of the hero and enemy templates. A dropped connection resumes from a snapshot, and after
a server crash the battle is rebuilt by replaying its log, so a restart does not lose anyone's
fight and content changes never alter an old battle.

### Every change of money and items is idempotent

Gold and items move through two ledgers written in the same transaction as the hero. Each client
operation carries an ID, so a retried request never pays twice or duplicates an item, and every
movement of a stack between bag, stash and treasury can be traced. This is the groundwork for
player trading and PvP loot.

### Content is data, balance is measured

Weapons, spells, enemies, maps and quests are JSON validated against one JSON Schema, checked both
in CI and by the server at start-up. Bots play a thousand seeded battles for every class and level,
and CI fails when dungeon win rates drift outside the agreed bounds.

### Small, but run like production

Sign-in is OAuth only, with no passwords stored. The server keeps just the provider and its user ID,
and only a hashed, truncated IP in the sign-in log. WebSocket connections have token-bucket rate
limits, idle timeouts and a cap per address. Migrations only go forward, a test rejects destructive
down migrations, and Prometheus metrics feed dashboards described as code. The admin panel listens
only inside my private network.

### Built with an AI assistant

The game is designed by me and built together with the Claude AI assistant through a spec-driven
pipeline: each stage starts with a written plan, ends with a green CI run and is recorded in the
architecture document.

The source code is private. I'm happy to walk through the architecture on a call.
