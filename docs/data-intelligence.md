# data-intelligence: design detail

The detail `capstone.data-intelligence`'s design tasks start from. The capstone's intent and
decisions are in [its note](../context/data-intelligence.md); Bunrei's boundaries as signatures
and schemas are in docproc's `context/bunrei.md`.

## Embedding spaces

For the `chunks` task. Source blobs stay in Mikoshi's blob storage; its database holds what the
stages derive from them, each stage's output a versioned artifact (source blob hash → extraction →
chunk → embedding) keyed by its input and configuration hash (model, revision, prompt, parameters,
chunker version), so a stage reruns only when its input or configuration changes. Embeddings live
in registered embedding spaces (model, dims, metric, normalization, prompt template), in one table
with a partial ANN index per space ([chunks](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/chunks.md)). A model change adds a space
and fills it by resubmitting the items through Bunrei, while the active space serves until the new
one is ready ([chunks](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/chunks.md#embedding-space), "Embedding space"), a chunker change
re-chunks, and only an extractor change reruns inference. Translation between spaces is limited to
truncation and quantization within one model; a learned mapping only bridges a migration.

## Bunrei

The service's settled shape:

- **State.** Bunrei owns only its jobs, its uploads, and each job's event stream; docproc's and
  docinfer's stores are facets of its internal state. A job is a root Entity folded from the
  events appended to its own JetStream subject under the expected-last-subject-sequence check,
  all Elemental's Event asks (`architecture/architecture.md`, "The elements");
  go-messaging's outbox serves its other events (`messaging.md`, "A stream-backed root").
- **API.** Go Elemental Queries and Commands over HTTP, with Events published on NATS; a large
  document arrives through go-web-sdk's resumable upload (draft-ietf-httpbis-resumable-upload-16),
  which Mikoshi mounts too. A nested `client` module holds the protocol types and the Go client
  ([protocol](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/protocol.md), [upload](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/upload.md)).
- **Results.** Results don't fit one NATS event, so Bunrei emits ordered result-batch events
  closed by a manifest; the consumer commits each batch in one transaction (evidence 7).
- **Distribution.** Jobs go through go-messaging's work-queue package, one job per input the
  unit of retry, inference fanned out inside it; spreading an input's parts across replicas
  waits until the acceptance run shows a replica is the bottleneck. docinfer ships no defaults;
  Bunrei sets every starting value (design page, "docinfer's configuration").
- **Caching.** Results are keyed by content and stage identity (docproc) and by capability,
  model, settings, and content (docinfer's root `doc.go`); content seen before is replayed.
- **Models and stages.** A request names a versioned processing profile, never models; each result
  records the profile's resolved identity, so the consumer registers the matching embedding space.
  Regex entities and sparse rows stay the consumer's.
- **Browser.** The browser reads only the consumer's stream, so Bunrei's events stay
  service-to-service, with no per-user authorization on its subjects.

The detail for the `protocol`, `state`, and `events` tasks:

- **State.** PostgreSQL holds docproc's index, docinfer's cache, and go-messaging's outbox and
  inbox, through `go-messaging/postgres`, for Bunrei's events other than a job's. Blob storage
  holds docproc's content by SHA-256 under `content/`, each job's staged input under `input/`, and
  the upload chunks under `upload/`. JetStream on file storage holds two streams: BUNREI_JOBS, a
  subject per job, `bunrei.job.<job>`, for the job's gap-free sequence, kept 30 days; and
  BUNREI_WORK, the work queue, with no maximum age. There is no BUNREI_UPLOADS stream. A sweep
  reactor deletes each store's entries past its age, blobs by prefix: `content/` at 67 days (a put
  rewrites an object older than 7), `input/` at 30, `upload/` at twice the 24-hour upload
  lifetime, docproc's index at 30, and the outbox and inbox at 7 (Bunrei's
  [`docs/configuration.md`](https://github.com/JaimeStill/capstone-bunrei/blob/main/docs/configuration.md#objects-submissions-uploads-and-sweep)).
  `messaging.md`'s subject and stream conventions govern a web service's events for committed
  command mutations, not a job's progress and result stream. Bunrei holds no state for an
  external service.
- **API.** Bunrei serves its routes under `/api`. The Commands are Submit, CompleteUpload, and
  CancelJob, the Queries GetJob, GetOutput, and ListProfiles ([protocol](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/protocol.md)). The upload itself is
  go-web-sdk's handler, mounted with a store that keeps each upload as a PostgreSQL row over
  chunks in Bunrei's blob storage, so any replica takes any chunk; its browser client is
  web-app-sdk's ([upload](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/upload.md)). The nested `client` module is tagged `client/vX`, from
  `client/v0.1.0`; consumers import it, and Bunrei imports none of them.
- **Results.** ~/docs' 28,937 chunk lines came to about 200 MB, sized with granite's
  768-dimension vectors; e5's have 1,024. Each result-batch event carries chunk records and
  vectors; the final event's manifest carries counts, a digest, and the sequence range. The
  consumer de-duplicates batches through go-messaging's inbox and checks completeness against the
  manifest.
- **Distribution.** Inference inside a job is bounded per capability. docinfer ships no defaults
  (docinfer's [`docs/no-defaults.md`](https://github.com/standards-lab/docinfer/blob/main/docs/no-defaults.md)),
  so Bunrei sets the starting values of `Bounds`, `Pending`, `BatchBytes`, and
  `join.Request.WordsPerSecond` from spike-model-layout's capacity targets, and of
  `job.Config.CheckpointEvery`, which sets how much work a crash repeats. Each replica's `Bounds`
  cap the requests it sends on Bunrei's `bulk`-class gateway key: vision 4, transcription 32,
  extraction 4, and embeddings 4. Each replica runs `workers` work workers and one dead-letter
  worker. When a replica is killed, another finishes its job from the job's checkpoint or from the
  result cache (docinfer's `job`).
- **Caching.** docproc's dispatch index keys by content SHA-256 and stage identity, docinfer's
  cache by capability, model, settings, and content (docinfer's root
  [`doc.go`](https://github.com/standards-lab/docinfer/blob/main/doc.go)); the content they name is
  held in blob storage by its SHA-256.
- **Models and stages.** Profiles live in Bunrei's configuration; the resolved identity names the
  models, dimensions, and chunker version. Bunrei calls the gateway with its own consumer key.
  Stages: inspect, extract, vision, transcribe, chunk, embed, and an extraction stage driven by a
  caller's prompt and JSON schema, whose hash joins the cache key. An active prompt override
  replaces a stage's default instructions; each attempt resolves the overrides at its start
  (Bunrei's [`docs/prompt-overrides.md`](https://github.com/JaimeStill/capstone-bunrei/blob/main/docs/prompt-overrides.md)),
  and its `started` event records the profile with the composed prompts.

### docinfer's configuration

Bunrei's docinfer configuration starts from the settings docinfer's acceptance settled (docinfer's
[`docs/acceptance.md`](https://github.com/standards-lab/docinfer/blob/main/docs/acceptance.md)):

- **Tokenizer.** The gateway serves the embedding tokenizer at `/embedding/v1/tokenize`, so through
  the gateway `embeddings.tokenizer` names the embeddings endpoint, and straight to a row it names
  the row's root. Either way it names the embeddings' own deployment.
- **Chunk length.** `embeddings.chunk_runes` is 8,192, the input length vLLM refuses before
  tokenizing, less the document prefix.
- **Served models.** Each capability's served model comes from the model listing's `root`, else
  its `served_model`.
- **Embedding prefixes.** e5's `input_types` are
  `{"document":{"prefix":"passage: "},"query":{"prefix":"query: "}}`, and Bunrei applies
  `Profile`'s `embedding_query` to its search queries.
- **Vision.** Vision sends Gemma 4's card sampling `{"temperature":1.0,"top_p":0.95,"top_k":64}` at
  concurrency 4, with `max_pixels` 2,580,480 and a 600 s `response_header_timeout`, since a
  non-streaming reply's header waits for up to 2,048 tokens.
- **Text layer.** `vision.layer_words` is 100 in cmd/docinfer and Bunrei, so a page whose text
  layer holds at least 100 words skips vision (docinfer's `docs/acceptance.md`,
  ["The layer-word threshold"](https://github.com/standards-lab/docinfer/blob/main/docs/acceptance.md#the-layer-word-threshold)).
- **Prompts.** A stage's prompt is its instructions, a blank line, then its specification. The
  settings' `prompt` holds a stage's default instructions, and the profile fixes each stage's
  specification in configuration. `standard@v1` names no specification, so it sends its vision
  prompt unchanged. A vision specification needs `standard@v2` and a new acceptance run.
- **Transcription.** Chat transcription sends `{"temperature":0}` with `max_tokens` 512 at
  concurrency 32.
- **Extraction.** Bunrei's `Extraction.WindowRunes` is 100,000.
- **Profile assembly.** cmd/docinfer and Bunrei build their pipelines through docinfer's `profile`
  package.
- **Hosting rows.** The hosting rows are tuned as general endpoints, never to docinfer's
  requests, so Bunrei shapes its requests to each row's measured limits.

### Open items

go-ai's transcription retry is the one question the layers leave open. The others are settled:
go-messaging v0.5.0's work queue dead-letters a job whose last delivery died, docproc v0.10.0
types each format's metadata record and adds a message's threading keys to its meta, and
docinfer v0.5.0's layer-word skip settles `text-layer` ("Text layer and vision"). A OneNote
picture is an image and goes to vision.

## Athena onto Bunrei

The mapping of `~/s2va/athena` onto Bunrei is the root's [athena](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/athena.md) note.

## Text layer and vision

For the `text-layer` and `vision` tasks. docinfer's acceptance ran over
[docs-corpus v0.2.0](https://github.com/standards-lab/docs-corpus/blob/main/docs/baseline.md),
then again with the text-layer skip (docinfer's
[`docs/acceptance.md`](https://github.com/standards-lab/docinfer/blob/main/docs/acceptance.md#docs-corpus-v020-with-the-text-layer-skip)).
spike-ai-pipeline's
[docinfer finding](https://github.com/JaimeStill/spike-ai-pipeline/blob/main/docs/findings/docinfer.md)
set the rules for thin and described pages.

- **text-layer.** docinfer v0.5.0 skips vision for a page whose text layer holds at least 100
  words. Where a layer holds the page, vision repeats it. pdftotext reads a two-column page column
  by column, and the finding's misses are mostly hyphenation and words split across the columns.
  At 100, vision skips 1,234 page images and loses the words of 3 thin pages.
- **vision.** docinfer keeps its starting prompt and card sampling, rejecting the finding's
  stricter prompt and lower temperature: 2 of the 1,234 pages with at least 100 layer words come
  back described, both one unreadable table (docinfer's `docs/acceptance.md`,
  ["Described pages"](https://github.com/standards-lab/docinfer/blob/main/docs/acceptance.md#described-pages)).
  "docinfer's configuration", "Prompts", says what adding a vision specification takes.

## Gateway load

For v1.ai.hosting's ask that chat stays responsive during a ~/docs-scale run: docinfer's run sent
3,470 vision images, 20,395 s of vision, and vision latency on gb10-2 rose to 38.9 s an image
under mixed load (spike-model-layout's `docs/layout.md`).

The capstone tunes each client's concurrency per alias live, against ai-hosting's row caps and
findings; a cap bounds only the worst case (ai-hosting's class profiles). No row serves
`/v1/audio/transcriptions`, so clients transcribe in chat mode (`context/ai-hosting.md`, "The audio
role transcribes over chat").

## The input reports

`cmd/docproc`'s report is holistic: an index page plus one page per distinct content, keyed by its
SHA-256, each listing the inputs that hold it, its part tree with each part's record metadata, and
its outputs inline (docproc's `docs/command.md`). docinfer's report, its pages linked to docproc's
by the input's SHA-256 and holding the full vision texts, transcripts, and chunks, is
v1.ai.inference's.

## Tool packaging

For the `tool-packaging` task: what Bunrei's image holds for docproc's tools, which all run
through the exec runner. Bunrei's
[`docs/image.md`](https://github.com/JaimeStill/capstone-bunrei/blob/main/docs/image.md) lists
each tool and where it comes from.

- **Base.** The image builds on `debian:13.8-slim`, a glibc base, and an apt pin takes only
  LibreOffice and liborcus from trixie-backports. Alpine with a static musl docproc-ooxml, Ubuntu
  26.04, and Debian 13's LibreOffice 25.2 were rejected.
- **Versions.** The image pins 7zz at 26.06 and fetches each docproc-* tool by its
  `tools/<format>/v*` tag, never as `latest`, which docproc's tool and Go module tags share.
  docproc builds on 64-bit platforms only.
- **soffice.** soffice runs through the exec runner, through docproc v0.12.0's
  `stages.Options.LibreOfficeExec`, so the image needs no docker socket.
- **SVG.** docproc renders SVG through rsvg-convert, at least 2.58, from Debian's `librsvg2-bin`,
  because Debian's ImageMagick lacks librsvg. ImageMagick's own MSVG renderer, which follows
  hrefs, was rejected.
- **Environment.** The tools run as the image's user, `bunrei`, with a minimal environment. The
  image sets `TMPDIR` and `work_dir` to its work volume, since each tool run's temporary files go
  under docproc's `TMPDIR`.
- **Memory.** Whenever a memory bound is set, the image bundles util-linux's `prlimit`, since the
  exec runner applies `RLIMIT_AS` through it before exec. `tool_memory` bounds each tool but soffice
  at 2 GiB, and docproc's `soffice_memory` key bounds soffice at 8 GiB, since soffice failed under
  4 GiB on the host. docproc's `docs/acceptance.md` gives each tool's peak memory
  ("Peak memory") and the bytes cap that bounds what a stage writes ("Bombs").
- **Routes.** Startup requires every docproc route not in `jobs.exclude`.
- **Publishing.** The image is built from its Dockerfile, not published, and showcase
  `bunrei-service` builds it.

## Data contexts

For the `contexts`, `items`, `hybrid-search`, `context-chat`, `analyses`, `bound-analyses`,
`context-history`, `agent-prompt`, and `standing-analyses` tasks.


The capstone's centerpiece, and the base of its AI story: a context is a node in a tree, as a
blobfs directory is, and bounds what the AI sees, as a working directory bounds a Claude Code
session.

- **Items** are files, records authored or posted through Mikoshi's API, and analyses. An item
  joins a context by reference and may join many; a context covers everything beneath it. Chunks
  and embeddings stay keyed by content, so a reference never re-embeds.
- **Query contexts** are saved filters: their items are whatever matches when read, and each
  new item's "item added" event is checked against them.
- **Hybrid search** fuses tsvector and pgvector rankings by reciprocal rank fusion inside the
  selected context, narrowed by facet filters; no reranker, since set A serves none.
- **Chat** is a tool-calling loop on go-ai's agent alias whose tools (search, list, read, run an
  extraction, read the event history) see only the selected context, in sessions Mikoshi stores.
  Only a person's request crosses a context boundary: the model may propose an analysis bound to
  another context, which runs on the person's approval. It needs no harness, and it is design
  input for experiment.harness.spike-go-harness.
- **Analyses** are saved as items with provenance (context, prompt or schema, model identity,
  cited items), searchable and citable later; **standing analyses** rerun when events say their
  context changed. They are the primitive of a later artifact system of dynamic applications.

The tree lives in Mikoshi, shaped to graduate (`capstone-graduation.context-tree-graduation`), as do
Mikoshi's web pieces under its `web/` boundary (`capstone-graduation.mikoshi-web-graduation`).

## Events

For the `events`, `lineage`, `standing-analyses`, and `signal-flow` tasks.


Events carry the state, the lineage, and the triggers, not only a log: causation and correlation
ids let a citation be walked back to the source bytes; one stream feeds the signal-flow view, a
per-layer latency waterfall, queue and retry pressure, and a context's activity; standing
analyses fire from them; and the chat reads them as data. A replica killed mid-job is a scripted
demo of recovery through redelivery, the cache, the checkpoint, and the manifest check.

The signal boundary: a model's token stream travels as SSE inside the one request that asked for
it, and dies with it. The chat's answer goes from go-ai to the browser through Mikoshi, and the
browser disconnecting cancels the generation. Only committed outcomes become go-messaging events,
one per committed turn or analysis, carrying lineage; live views (the stage timeline, signal flow)
read events, never streams. Deltas stay off JetStream: each publish waits on an ack, each outbox
event costs a row and a transaction, and the stream keeps every event until its `MaxAge`. The SSE
codec is go-core's, its writer go-web-sdk's, and go-ai reads through the codec (`.mikoshi`'s
`sse-codec`, `sse-writer`, and `go-ai-sse`).

Evidence 15 is decided: the browser reads Mikoshi's stream through Mikoshi's SSE relay
(`.mikoshi` `event-relay`), not NATS over WebSocket
([events](https://github.com/JaimeStill/capstone-data-intelligence/blob/main/context/events.md#the-browsers-transport), "The browser's transport").

## The presentation

For the `presentation` task.


A live run through the Mikoshi client, directed by a presenterm deck in the root's
`presentation/` (diagrams from `~/tau/diagrams/ingredients`, laid out as
`~/presentations/open-inference-stack`): the signal flow layer by layer, the merits of an
elemental architecture, and each layer's expansion points (external connectors into the context
model, the fold-scrubber, replay to a new consumer, the artifact system, the graduations).
