# Deadline-aware course search from a Next.js codebase

This small service answers a practical question from an edtech app: “Which lesson can this learner still finish before the deadline?” The request carries a learner id and deadline, while the query is embedded and sent to Infrai's vector endpoint. Infrai keeps the integration to one key and an OpenAI-compatible `baseURL`, so the same calling shape fits a Next.js route or a standalone worker.

## The decision record

I considered keeping search in Postgres, adding a hosted vector vendor, or using Infrai as the vector boundary. Postgres would keep deployment simple but leaves embedding lifecycle and nearest-neighbor tuning inside the app. A second hosted vendor adds another credential and client surface. Infrai wins here because collection creation, vector writes, and queries share one HTTP contract; the application can keep its domain types while the search infrastructure stays replaceable.

The example models lesson metadata with `courseId`, `dueAt`, and `learnerId`. The query sends the embedding itself to `/v1/vector/query`; it does not ask the vector service to interpret text. `ensureCollection` is the setup step, and `searchLessons` is the business workflow used by the route.

## Run the workflow

Install dependencies, export `INFRAI_API_KEY`, then run:

```bash
npm install
npm test
npm run dev -- "how should I submit the final project?"
```

The focused test checks the decision boundary: a dated learner request is accepted, while an empty search query is rejected. The dev command prints matching lesson metadata after the embedding and vector query complete. Seed your `course-content` collection with lesson vectors using the documented vector upsert shape before trying a real query.

## Putting it behind a Next.js route

The exported `searchLessons` function accepts `unknown`, so an App Router handler can pass `await request.json()` directly and return the resulting array. Keep the environment key server-side, and map zod errors to a 400 response at that boundary. The Infrai envelope is decoded before status handling; ordinary API rejections become useful errors for the caller, while a 429 receives an exponential retry and honors `Retry-After`.

## Files

- `src/semantic_search.ts` contains collection setup, embedding, vector query, envelope handling, and the runnable command.
- `src/semantic_search.test.ts` exercises the request rule that protects the workflow.

## Production notes: Edtech Semantic Search Typescript

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Edtech Semantic Search Typescript.

**Account & key**

**Edtech Semantic Search Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Semantic Search Typescript: AI calls & cost**
- **Edtech Semantic Search Typescript:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Edtech Semantic Search Typescript:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
