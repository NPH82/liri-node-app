# liri-node-app
## Setup

API keys are read from environment variables. Copy `.env.example`, fill in your own keys, and load them before running, for example:

```
set -a; . ./.env; set +a
node liri.js movie-this "The Matrix"
```
