# LazyCloud examples

Complete projects built on [LazyCloud](https://lazycloud.dev), in Python and Go.
The [guides](https://docs.lazycloud.dev/examples) explain what each one is made of
and how to run it.

Download a project with the CLI:

```bash
uv tool install lazycloud-client
lazycloud example download company-site
lazycloud example download company-site --language go
```

A download requires the SDK version of the CLI that wrote it. The projects under a
tag here are the ones that release's CLI downloads.

LazyCloud publishes this repository with each release, so it takes no pull
requests. Send questions and problems to support@lazycloud.dev.

Licensed under the [Apache License 2.0](LICENSE).

## Projects

| Project | What it is | Languages |
| --- | --- | --- |
| [coding-agents](coding-agents) | Work with an agent on a devbox, turn labeled GitHub issues into pull requests in sandboxes, and score the agent nightly. | Python, Go |
| [company-site](company-site) | A public company website with a waitlist form that stores signups and emails each one a confirmation. | Python, Go |
| [image-studio](image-studio) | A Next.js and FastAPI studio that generates images on a GPU, streams progress, and keeps a gallery. | Python |
| [invoice-reader](invoice-reader) | Turn invoice PDFs into checked rows with an LLM, one upload or a whole folder at a time, and download them as CSV. | Python, Go |
| [lora-fine-tune](lora-fine-tune) | Fine-tune a small LLM for text-to-SQL with LoRA, score it against the base model, and serve both with vLLM. | Python |
| [purchase-approvals](purchase-approvals) | An internal page where a team submits purchase requests, an approver decides each one and each decision is posted to Slack. | Python, Go |
| [quickstart](quickstart) | Run a function on remote compute and serve it over HTTP. | Python, Go |
| [revenue-dashboard](revenue-dashboard) | A private sales dashboard that pulls Stripe payments every 15 minutes and charts this week against last week. | Python, Go |
| [video-highlights](video-highlights) | Turn videos in your S3 bucket into chapters, highlight clips and thumbnails, with a signed callback when each run finishes. | Python, Go |
| [weekly-reports](weekly-reports) | Query Postgres every Monday, have an LLM write the commentary and send the report by email and Slack. | Python, Go |
