# Changelog

All notable changes to Empneon Core are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/). Before 1.0, a minor release may change the supported
API with migration notes.

## [Unreleased]

### Migration notes
- **Database schema 14** adds a `cognition_usage.deliberate_clod1` flag (`NOT NULL DEFAULT 0`),
  **schema 15** adds an `embedding_usage` table, and **schema 16** adds a `memory_state` table. All
  migrations are automatic and forward-only on first open, and an older runtime then refuses the
  file. Back up the database plus its `-wal` and `-shm` files before upgrading.

### Changed
- Sims 4 dialogue prompts now bound large serialized identity/state fields and the default large
  model context estimate is 16,384 tokens, preventing Bionic context-size failures from oversized
  adapter state.
- Local LM Studio-compatible structured and streaming chat-completion requests now set
  `reasoning_effort: "none"` so LM Studio Bionic models do not spend output budget on hidden
  reasoning content. If Bionic still returns empty structured content after exhausting its output
  budget, Empneon retries that request through LM Studio's native `/api/v1/chat` with reasoning off.
- `EpisodicMemoryStore.delete` now also deletes the event's vector in the same transaction when the
  vector tables exist, so deleting an event no longer leaves an orphaned vector. It creates no table,
  honors `commit=False`, and a belief-backed event still raises before anything is removed. No
  schema change or migration.

### Added
- `VectorMemoryStore.prune_orphans()` and `SemanticMemoryIndex.prune_orphans()` delete vectors whose
  event no longer exists (older orphans or raw SQL deletes); idempotent, returns the count, and
  honors `commit=False`.
- Reversible memory decay, first slice (`empneon.core.memory.state`): `MemoryStateStore` with
  `archive`, `restore`, `record_recall`, computed `salience_for`, and a bounded `sweep` with a
  caller-supplied policy, plus the pure `salience` function. Opt-in `include_archived=False` on
  `EpisodicMemoryStore.get_for_agent` and `SemanticMemoryIndex.search`; defaults, `get`, timeline,
  and replay are unchanged. Archiving only flags existing events (nothing is deleted or created),
  and events backing a belief or cited by an action record are never archived.
- Embedding usage telemetry: `UsageMeteredEmbeddingProvider`, `EmbeddingOutcome`, and
  `EmbeddingUsageSink` record one row per `embed` call (latency including retries, status, HTTP
  status, prompt tokens, and a `DegradationReason` for failures) in the new `embedding_usage` table
  when `ConfiguredProviderRouter.embedding_provider_for(..., usage=UsageStore(conn).embedding_sink())`
  is used. `UsageStore.telemetry()` gains an `embeddings` key (omitted for per-agent calls), and
  generation aggregates are unchanged. Opt-in; no texts, queries, or vectors are stored or logged.
- Directors, first slice (`empneon.core.directors`): `Director`, `DirectorView`, `Opportunity`,
  `to_request`, `run_directors`, and a throwaway `IdleCheckInDirector`. Directors only propose
  requests for cognition; Core bounds, clamps, and converts them deterministically and the host
  submits them. Opt-in, in memory, and no schema or existing-contract change.
- Opt-in streaming generation: `StreamingLLMProvider` (`stream(request)` yields text deltas),
  implemented by `OpenAICompatibleProvider` and `LMStudioProvider` (through its OpenAI-compatible
  endpoint, without the native `reasoning: off` option) and wrapped by `ResilientProvider.stream`,
  which retries only before the first chunk and counts stream failures once toward the circuit
  breaker. `ConfiguredProviderRouter.stream_for(task)` builds one when the config sets
  `streaming: true`. The non-streaming API and `provider_for` are unchanged.
- `PriorityScheduler(aging_per_second=...)` opts in to aging so long-waiting low-urgency requests are
  eventually served instead of starved. The default `0.0` keeps strict urgency ordering, and
  deadline expiry is unchanged.
- `CognitiveRuntime.decide_dynamic` records a deliberate policy choice of CLOD 1 as a usage row
  flagged `deliberate_clod1`, and `UsageStore.telemetry()` gains a `deliberate_clod1` count, kept
  separate from `by_degradation`. `UsageStore.record(deliberate_clod1=...)` and
  `UsageRecord.deliberate_clod1` expose it, `CognitiveRuntime(on_deliberate=...)` reports it without
  writing, and the Sims 4 backend flags its own CLOD 1 rows through that hook.

## [0.5.0] - 2026-11-17

### Migration notes
- **Database schema 13** adds a nullable `cognition_usage.degradation_reason` column. The migration
  is automatic and forward-only on first open, and an older runtime then refuses the file. Stop every
  Empneon process and back up the database plus its `-wal` and `-shm` files before upgrading.
- `get_for_agent(limit=...)` on the event, belief, and action-record stores now raises `ValueError`
  for `0` or a negative limit (a negative limit used to mean unlimited).
- `CognitiveRuntime.process` records a `failed` result when `adapter.execute` raises instead of
  propagating the exception, and `resolve_with_fallback` degrades a `ValueError` (invalid model
  output) to CLOD 1 instead of raising.
- Provider URLs must use `http` or `https`; any other scheme is rejected before a network call.
- `AgentStateSnapshot` raises a clear `ValueError` for malformed `intents`, `state_paths`, or
  `schema_version`; `VectorMemoryStore` rejects reopening a table with different dimensions; and
  `PriorityScheduler.submit` discards expired entries before raising `SchedulerFull`.
- Import paths are unchanged. `DegradationReason` moved to `empneon.core.contracts` and is still
  importable from `empneon.core.clod`, and `UsageStore.telemetry()` gains a `by_degradation` key.

### Added
- `SemanticMemoryIndex` and `SemanticMatch` (`empneon.core.memory.semantic`): index event
  descriptions with an `EmbeddingProvider` and search them by meaning, scoped to the events an agent
  participated in or observed, with backfill and removal. `VectorMemoryStore.existing()` opens a
  vector table without knowing its dimensions.
- `EmbeddingProvider`, `EmbeddingResult`, `OpenAICompatibleEmbeddingProvider`, and
  `ResilientEmbeddingProvider`: opt-in embeddings (batching, L2 normalization, validated responses)
  built with `ConfiguredProviderRouter.embedding_provider_for()` from an explicit `embedding` task,
  with the same `retry` and `circuit_breaker` blocks as chat providers.
- `Clod` `IntEnum` for the five cognitive levels; plain integers are still accepted.
- `DegradationReason` and an optional `on_degrade` callback on `resolve_with_fallback`.
- `ProviderError.status` (HTTP status code when an endpoint returned one).
- `PriorityScheduler.expire()` and `RequestDeadlineExceeded.request`.
- Standard-library logging under the `empneon` logger namespace (`NullHandler` only; no prompts,
  replies, keys, or exception text are logged).
- Keyword-only `commit` argument on every store mutator, so callers can own the transaction.
- `CognitiveRuntime(enforce_deadlines=True)` enforces `deadline_ms` around the resolver and
  degrades to CLOD 1 on timeout (default off).
- `ResilientProvider` and `RetryPolicy` for opt-in retry with backoff, jitter, and `Retry-After`;
  `ConfiguredProviderRouter` enables it from a `retry` config block.
- `CircuitBreaker`, `CircuitBreakerPolicy`, `BreakerRegistry`, and `CircuitOpenError`: opt-in
  circuit breaker for providers, enabled from a `circuit_breaker` config block and shared across
  per-call routers.
- `validate_decision` and optional `intents` / `state_paths` adapter capabilities:
  `CognitiveRuntime.process` rejects decisions an adapter said it cannot execute, without calling
  `execute`. Nothing changes for adapters that do not publish the keys.
- `CognitiveRuntime(usage=...)` persists degradations to CLOD 1 with their `DegradationReason`;
  `UsageStore.record(degradation_reason=...)` and `UsageStore.telemetry()["by_degradation"]`.
  `DegradationReason` now lives in `empneon.core.contracts` (still importable from
  `empneon.core.clod`). `CognitiveRuntime(on_degrade=...)` reports the reason without writing, for
  adapters that keep their own usage rows; the Sims 4 adapter records reasons for player-dialogue
  fallbacks this way.
- `ProviderError.retry_after` and `ProviderError.transport`.
- `py.typed` marker so downstream type checkers use Core's inline types.
- `CLAUDE.md` guide for AI coding agents and contributors.

### Changed
- Provider requests accept only `http` and `https` URLs; any other scheme (for example `file:`) is
  rejected before any network call and reported as a non-retryable `ProviderError`.
- CI enforces the ruff rule sets `B`, `SIM`, and `S` in addition to `E, F, I, UP`, and fails when
  Core test coverage drops below 90%.
- Database schema 13: nullable `cognition_usage.degradation_reason` column (automatic,
  forward-only migration; back up the database and its `-wal`/`-shm` files first).
- `resolve_with_fallback` degrades invalid model output (`ValueError`) to CLOD 1 instead of
  raising.
- `CognitiveRuntime.process` records a `failed` result when `adapter.execute` raises, instead of
  losing the decision.
- `PriorityScheduler.submit` discards expired entries before reporting `SchedulerFull`.
- LM Studio and OpenAI-compatible providers share one private HTTP transport.
- `OpenAICompatibleProvider.api_key` is hidden from `repr()`.
- `get_for_agent(limit=...)` on the event, belief, and action-record stores rejects `0` and
  negative limits.
- A malformed agent-state `schema_version` raises a clear `ValueError`.
- `VectorMemoryStore` documents its Euclidean (L2) distance, rejects reopening a table with
  different dimensions, and no longer depends on `sqlite3.Row`.
- CI runs on Python 3.11 and 3.12 and prints a Core coverage summary (not a gate).
- `docs/api.md`, `CONTRIBUTING.md`, and `core/README.md` match the repository layout, PyPI
  distribution, and CI commands.

## [0.4.0] - 2026-07-30

Tagged release `v0.4.0`. See the
[GitHub release](https://github.com/mf-rl/Empneon/releases/tag/v0.4.0) for details.
