# Waypoint

A daily geography game: each day players get five real news stories, reveal up to three AI-written clues per story, drop a pin on a world map and score by how close they land to where the event happened.

**Context:** Personal / hackathon project · **Stack:** React, Vite, Leaflet, Python, FastAPI, Mangum, AWS Lambda, API Gateway, DynamoDB, S3, CloudFront, AWS Bedrock (Claude 3 Haiku), OpenRouter, NewsAPI, AWS SAM

![Gameplay](assets/Gameplay.png)

## Summary
- A news-based guessing game needs fresh stories every day, an accurate location for each one and fair scoring, without paying for an AI call on every visit.
- Build the game and a serverless backend that builds one story set per day and serves it to every player.
- Built a FastAPI backend that runs on Lambda through Mangum. It pulls headlines from NewsAPI, pre-filters them for stories with a clear location, uses an LLM (Bedrock or OpenRouter) to extract each event's location as a bounding box and write clues, and caches the daily set in DynamoDB with conditional writes. The React front end is served from S3 through CloudFront, and the whole stack is defined in one SAM template.
- A deployable game with five daily rounds, a 60-second timer, distance-based scoring, a daily leaderboard, player stats and a shared pin map, deployed and torn down with one script each.

## How it works
- Daily build: NewsAPI headlines -> geocodable pre-filter -> LLM extracts a bounding box -> LLM writes three clues -> cached in DynamoDB `waypoint-cache`. One build serves every player that day.
- Cache writes use a DynamoDB condition (`attribute_not_exists`), so concurrent cold starts cannot overwrite a day's story set once it is saved.
- Scoring: `5000 * exp(-distance_km / 2000) * clue multiplier * time multiplier`. Distance is measured to the nearest edge of the event's bounding box, so a guess inside the region scores full distance credit. Using 2 or 3 clues multiplies the score by 0.70 or 0.45; answering in under 15 or 30 seconds adds 10% or 5%.
- Results, leaderboard rows and player history go to DynamoDB `waypoint-data`. Players are keyed by a device hash: client fingerprint header plus IP when a fingerprint is sent, otherwise IP plus user agent.
- CloudFront routes `/api/*` to API Gateway and Lambda, and everything else to the S3 bucket.

## Layout
```
backend/main.py          FastAPI app, rate limiting, router registration, Lambda handler
backend/routers/         stories, clues, score, leaderboard, stats, meta, wireroom (shared pin map)
backend/services/        news.py (NewsAPI), geo.py (bounding boxes), llm.py (Bedrock/OpenRouter), cache.py (DynamoDB)
backend/database.py      DynamoDB reads and writes for game data
frontend/src/            screens (Splash, Game, Result, Final, Stats), components (MapView, CluePanel, TimerBar, Leaderboard), hooks
template.yaml            SAM stack: two DynamoDB tables, Lambda, HTTP API, S3, CloudFront
scripts/                 deploy, destroy, update-backend, logs
```

## Run it
Local runs need AWS credentials and the two DynamoDB tables (created by the deploy script).
```bash
# Backend (port 8000)
cd backend
cp .env.example .env    # NEWS_API_KEY, AWS_REGION, AI_PROVIDER (bedrock or openrouter), BEDROCK_MODEL_ID or OPENROUTER_API_KEY / OPENROUTER_MODEL
pip install -r requirements.txt -r dev-requirements.txt
uvicorn main:app --port 8000 --reload

# Frontend (port 5173)
cd frontend
cp .env.example .env    # VITE_API_URL=http://localhost:8000
npm install
npm run dev
```
Deploy to AWS with the SAM CLI installed: `export NEWS_API_KEY=<your-key>`, then `./scripts/deploy.sh`. `./scripts/destroy.sh` removes the stack. Table names can be overridden with `CACHE_TABLE` and `DATA_TABLE`.
