# liri-node-app
## Setup

Requires Node.js 18 or newer (it uses the built-in `fetch`). Run `npm install` first.

API keys are read from environment variables. Copy `.env.example`, fill in your own keys, and load them before running, for example:

```
set -a; . ./.env; set +a
node liri.js movie-this "The Matrix"
```
