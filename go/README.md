# PixVerse Go SDK for RunAPI

The PixVerse Go SDK is the language-specific package for PixVerse on RunAPI. Use this package for text-to-video, image-to-video, reference-guided video editing, transitions, and video extensions when your application needs typed request structs, task status lookup, and consistent RunAPI errors in Go.

This README is the Go package guide inside the public `pixverse-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/pixverse; for API reference, use https://runapi.ai/docs/api/pixverse/text-to-video; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
go get github.com/runapi-ai/pixverse-sdk/go@latest
```

## Quick start

```go
import (
  "context"

  "github.com/runapi-ai/pixverse-sdk/go/pixverse"
)

client, err := pixverse.NewClient() // reads RUNAPI_API_KEY
task, err := client.TextToVideo.Create(context.Background(), pixverse.TextToVideoParams{
  CommonVideoParams: pixverse.CommonVideoParams{
    Model:            pixverse.ModelV6,
    Prompt:           "A horse galloping across a sunset beach",
    OutputResolution: pixverse.OutputResolution720P,
    DurationSeconds:  5,
  },
  AspectRatio: pixverse.AspectRatio169,
})
status, err := client.TextToVideo.Get(context.Background(), task.ID)
```

Use `Create` when you want to submit a task and return quickly, `Get` when you need the latest task state, and `Run` when a script should create and poll until completion. In web request handlers, prefer `Create` plus webhook or later `Get` polling so a worker is not held open.

RunAPI-generated file URLs are temporary. Download and store generated videos in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use the public Go module with `github.com/runapi-ai/core-sdk/go` options when building video services, CLIs, or workers. The available resources are `TextToVideo`, `ImageToVideo`, `EditVideo`, `TransitionVideo`, and `ExtendVideo`. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys or callback secrets.

## Links

- Model page: https://runapi.ai/models/pixverse
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/pixverse/text-to-video
- Pricing and rate limits: https://runapi.ai/models/pixverse
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/pixverse-sdk

## License

Licensed under the Apache License, Version 2.0.
