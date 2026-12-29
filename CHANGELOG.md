# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint
## 1.13.0 — work-in-progress checkpoint

- Added 2 new simulated adapter tests: temperature affects metrics and determinism across calls
- All 37 backend tests pass



Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint
## 1.9.1 — work-in-progress checkpoint

- Fixed SimulatedAdapter._calculate_metrics docstring to accurately document edge case guards: TPOT and throughput are clamped to a minimum of 0.01 when completion_tokens is 0
- Added test_simulated_adapter_edge_case_zero_completion test verifying correct behavior when max_tokens=0
- All 35 backend tests pass



Partial code published for continued development. Known issues: STATUS.md.

## 1.8.1 — work-in-progress checkpoint

- Fixed deterministic hash in SimulatedAdapter: replaced Python's non-deterministic `hash(self.model)` with `hashlib.sha256(self.model.encode()).hexdigest()[:2]` to ensure consistent `base_completion` calculation across Python process invocations. The simulated adapter now produces truly deterministic results given the same model, prompt, and temperature, regardless of `PYTHONHASHSEED` settings.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.1 — work-in-progress checkpoint

Partial code published for continued development. Internal improvement: improved deterministic seed in SimulatedAdapter.

### Backend
- Improved deterministic seed in SimulatedAdapter: increased SHA256 hash truncation from 8 to 16 hex characters (32 → 64 bits), reducing collision probability while maintaining full reproducibility
- All 34 existing tests pass

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Backend
- Added `SimulatedAdapter` implementing `LLMAdapter` interface for benchmarking without external API keys
- Updated adapter factory to support `SIMULATED` provider type via `ProviderType.SIMULATED`
- Added deterministic token timing metrics (TTFT, TPOT, throughput) suitable for token-speed benchmarking
- All adapter outputs are deterministic given request parameters (seed derived from model+prompt+temperature)
- 4 new adapter factory tests for simulated provider

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Implemented llm-adapters feature: LLM provider adapters for real inference benchmarking.

### Backend
- Added base `LLMAdapter` interface with common metrics (TTFT, TPOT, throughput) and key redaction
- Implemented OpenAI-compatible adapter (OpenAI, vLLM, LM Studio, etc.) with streaming support
- Implemented Anthropic adapter (Claude models) with streaming support
- Implemented Google Gemini adapter with streaming support
- Implemented Ollama adapter (local models) with streaming support
- Added adapter factory for provider selection via `ProviderType` enum
- Updated `InferenceService` to route requests to real adapters for non-simulated providers
- Maintained simulated provider for testing without API keys
- 9 new adapter factory tests, all 30 backend tests pass

### Frontend
- No frontend changes required (existing provider selector works with new adapters)
- All 7 frontend tests pass, typecheck and build succeed

### Configuration
