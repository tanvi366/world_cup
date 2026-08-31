# World Cup Database

A PostgreSQL database modeling FIFA World Cup match results (2014 & 2018),
with a shell-scripted data importer and a suite of analytical queries.

## Overview
Two tables — `teams` and `games` — track every match from the knockout
stages of the 2014 and 2018 World Cups, including round, score, and
winner/opponent, normalized so team names aren't duplicated across rows.

## Schema
- **teams** (`team_id` PK, `name` unique)
- **games** (`game_id` PK, `year`, `round`, `winner_id`/`opponent_id` FKs → teams, `winner_goals`, `opponent_goals`)


## Setup
\`\`\`bash
createdb worldcup
psql worldcup < schema.sql
./seed.sh
\`\`\`

## Usage
\`\`\`bash
./queries.sh
\`\`\`

## Example output
\`\`\`
Winner of the 2018 tournament team name:
France

List of teams that start with 'Co':
Colombia
Costa Rica
\`\`\`

## What I learned
- Normalizing many-to-one relationships (teams referenced by two FKs in one table)
- Writing idempotent seed scripts (checking if a team exists before inserting)
- Aggregate functions, joins, and UNION queries in PostgreSQL

## Tech
PostgreSQL, Bash, psql
