You’re building a lightweight “position service” that tracks ERC-20 balances for wallet addresses by consuming transfer events and exposing them over HTTP.

Requirements:

- Implement a single endpoint `GET /balances/:address` that returns the latest balance per token contract for the provided address.
- Accept an in-memory event feed (you can hardcode or stream from stdin) composed of JSON objects with fields: `from`, `to`, `token`, `amount` (unsigned integers in token base units), and `timestamp` (ISO string).
- Apply events in timestamp order. For each event: subtract `amount` from the sender’s balance for the token, add it to the receiver, and ignore events that would drive a balance negative (they should be skipped with a log statement).
- Keep everything in memory (dictionary / map is fine) and make the endpoint respond in O(number of tracked tokens for the address).
- Provide unit tests (or a quick integration test) that proves:
	- Applying multiple events updates balances correctly.
	- Skip logic prevents negative balances.
	- HTTP endpoint returns the expected payload (shape `{ token: balance }`).

Notes:
- Pick the stack you’re most comfortable with (NestJS controller/service, FastAPI or Django Ninja endpoint, or a simple Rust Axum route).
- Aim for production habits in miniature: clean module split, types, validation, and basic error handling.
- Expect to demo by replaying a tiny event list and showing the endpoint response.

Instructions:
- You have 20 mins to complete this Challenge.
- You are allowed use Google to search for basic information.
- Because this is "Easy" challenge, You are NOT allowed to LLMs.
