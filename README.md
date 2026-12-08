# PokeDex

A Pokedex that runs on Cloudflare Workers.

## Overview

PokeDex lets you search Pokemon by name or number, browse the full Pokedex and build trainer teams of up to six. It runs on Cloudflare Workers with static assets and stores teams in Cloudflare D1.

## Features

- Search by name or Pokedex number
- Browse the full Pokedex
- Trainer team builder backed by Cloudflare D1
- JSON API for search, browsing and teams

## Tech Stack

- **Language:** JavaScript
- **Framework:** Cloudflare Workers, plain HTML and CSS
- **Database:** Cloudflare D1
- **Tools:** Wrangler

## Architecture

A Worker in `src/index.js` serves the API routes `GET /api/pokemon`, `GET /api/pokedex`, `GET /api/team` and `POST /api/team`, and the static front end in `public/` is served as Worker assets. Pokemon data comes from `src/pokemon.json` and teams are stored in D1, with the schema in `migrations/0001_init.sql`.

## Getting Started

### Prerequisites

- Node.js and npm
- A Cloudflare account for deployment

### Installation

```sh
git clone https://github.com/aprameyak/PokeDex.git
cd PokeDex
npm install
npx wrangler d1 execute pokedex-db --local --file migrations/0001_init.sql
```

### Usage

```sh
npx wrangler dev
```

Deploy with `npm run deploy`.

Live site: https://pokedex.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
