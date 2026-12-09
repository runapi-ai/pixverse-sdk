# PixVerse JavaScript SDK for RunAPI

The PixVerse JavaScript SDK is the language-specific package for PixVerse on RunAPI. Use this package for text-to-video, image-to-video, reference-guided video editing, transitions, and video extensions when your application needs typed request bodies, task status lookup, and consistent RunAPI errors in JavaScript or TypeScript.

This README is the JavaScript package guide inside the public `pixverse-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/pixverse; for API reference, use https://runapi.ai/docs/api/pixverse/text-to-video; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
npm install @runapi.ai/pixverse
```

## Quick start

```typescript
import { PixVerseClient } from '@runapi.ai/pixverse';

const client = new PixVerseClient(); // reads RUNAPI_API_KEY
const task = await client.textToVideo.create({
  model: 'pixverse-v6',
  prompt: 'A horse galloping across a sunset beach',
  output_resolution: '720p',
  duration_seconds: 5,
  aspect_ratio: '16:9',
});
const status = await client.textToVideo.get(task.id);
```

Use `create` when you want to submit a task and return quickly, `get` when you need the latest task state, and `run` when a script should create and poll until completion. In web request handlers, prefer `create` plus webhook or later `get` polling so a worker is not held open.

RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use the TypeScript types in `src/types.ts` and the resource classes under `src/resources` when building video applications. The available resources are `textToVideo`, `imageToVideo`, `editVideo`, `transitionVideo`, and `extendVideo`. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys or callback secrets.

## Links

- Model page: https://runapi.ai/models/pixverse
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/pixverse/text-to-video
- Pricing and rate limits: https://runapi.ai/models/pixverse
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/pixverse-sdk

## License

Licensed under the Apache License, Version 2.0.
