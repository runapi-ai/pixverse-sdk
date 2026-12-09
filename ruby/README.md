# PixVerse Ruby SDK for RunAPI

The PixVerse Ruby SDK is the language-specific package for PixVerse on RunAPI. Use this package for text-to-video, image-to-video, reference-guided video editing, transitions, and video extensions when your application needs request bodies, task status lookup, and consistent RunAPI errors in Ruby.

This README is the Ruby package guide inside the public `pixverse-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/pixverse; for API reference, use https://runapi.ai/docs/api/pixverse/text-to-video; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
gem install runapi-pixverse
```

## Quick start

```ruby
require "runapi/pixverse"

client = RunApi::PixVerse::Client.new # reads RUNAPI_API_KEY
task = client.text_to_video.create(
  model: "pixverse-v6",
  prompt: "A horse galloping across a sunset beach",
  output_resolution: "720p",
  duration_seconds: 5,
  aspect_ratio: "16:9"
)
status = client.text_to_video.get(task.id)
```

Use `create` when you want to submit a task and return quickly, `get` when you need the latest task state, and `run` when a script should create and poll until completion. In web request handlers, prefer `create` plus webhook or later `get` polling so a worker is not held open.

RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use Ruby keyword arguments and the `RunApi::Core` error classes when building video jobs, Rails workers, or scripts. The available resources are `text_to_video`, `image_to_video`, `edit_video`, `transition_video`, and `extend_video`. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys or callback secrets.

## Links

- Model page: https://runapi.ai/models/pixverse
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/pixverse/text-to-video
- Pricing and rate limits: https://runapi.ai/models/pixverse
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/pixverse-sdk

## License

Licensed under the Apache License, Version 2.0.
