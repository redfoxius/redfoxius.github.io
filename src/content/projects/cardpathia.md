---
title: Cardpathia
summary: A card roguelite built on Carpathian folklore, for Android. You walk through four acts as a shapeshifter, build a deck of spells and switch between Man and Wolf mid-battle. Nine languages, a separate free edition, and a bot-driven balance simulator.
group: product
status: In development, preparing a closed test on Google Play
stack: [Godot 4, GDScript, GUT, GitHub Actions]
order: 5
---

## The idea

Slay-the-Spire-style deck building, but rooted in Hutsul and Boyko folklore instead of generic
fantasy. The first hero, the Kharakternyk, is a shapeshifter: every card belongs to a form (Man,
Wolf or either), and changing form mid-turn is the central decision. Enemies are the
folk-demonology creatures of the Carpathians, with descriptions drawn from published
ethnographic collections.

A run goes through four acts, the last one secret and opened by three hidden conditions that
the player has to discover. Three heroes play differently: the Kharakternyk switches forms, the
Molfarka works with a different rhythm of spells, and the Pysankarka builds patterns of three
symbols per turn. Between runs a village hub unlocks permanent progress.

## Where it is now

Complete runs are playable end to end: roughly 60 enemies and bosses with rotating encounter
variants per act, a map per act, rewards, a campfire, a shop, events, a bestiary and an
in-game book, ten difficulty steps, vows that restrict a run in exchange for a bonus, and about
fifty relics across the three heroes.

The Google Play listing is ready in all nine languages, with its icon, feature graphics and
screenshots. The store build contains only the free part of the game, stripped at export, and a
one-time in-app purchase to unlock the full version is specified.

It ships in nine languages (Ukrainian, English, Polish, Romanian, Hungarian, Spanish, Italian,
French, German); a test enforces that every string exists in every language with identical
placeholders. There is also a free edition produced from the same code base by a set of
allowlists: new content is excluded by default, so nothing leaks into the free build by
accident.

## Decisions worth explaining

### Content as generated data, tests as the safety net

Cards, enemies and encounters are generated from tables by a build script into Godot
resources, so a balance change is a diff in a table, not a hunt through scenes. About 480 unit
tests cover the battle engine, every enemy's AI, statuses, vows, relics, the book and the
locales, and they run on every pull request.

### A bot and a simulator instead of guesswork

A headless simulator plays full runs with a bot at a given difficulty, with a chosen relic or
vow, and reports win rates. New content is checked against guardrails (for example, a common
relic may not raise the win rate by more than a few points) before it is accepted, and the
numbers are reported alongside the pull request.

### One mechanism for restrictions

Vows, the free edition and hero-specific content all filter cards and relics through the same
registry of predicates. Adding a vow means adding a predicate and a description, not touching
the reward, shop and book code separately.

### Built with an AI assistant, openly

The game is designed by me and built together with the Claude AI assistant: specs, plans,
implementation, tests and reviews go through a spec-driven pipeline, and the art and sound are
produced by the project's own generator scripts and AI tools. The credits screen in the game
says so.

The source code is private. I'm happy to walk through the architecture on a call.
