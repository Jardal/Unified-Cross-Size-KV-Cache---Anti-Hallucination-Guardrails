### Feature Proposal: Unified Cross-Size KV-Cache Architecture

#### Summary
Standard LLM systems waste massive computational resources when handing off a conversation between small and large models. We propose a unified architecture for model families (e.g., Gemma 2B to 27B) with **natively compatible KV-cache structures**. This enables instant context transfer, zero-latency speculative decoding, and real-time rollback when small models hit high-entropy (uncertain) tokens.

---

### The Problem: Why Current Architecture is Inefficient

Imagine a standard customer support setup or local agent:
1. A **small model (2B)** streams responses fast and cheap.
2. At token 150 (e.g., a complex legal or technical question), the small model gets "confused" (high logprob entropy / uncertainty).
3. Currently, to pass this query to a **large model (27B)**, the system must:
   * Stop generation.
   * Send the entire past context + generated text back to the 27B model.
   * **Recompute the entire prompt (Prefill phase)** from scratch on the large model.
   * This creates a visible 2–5 second lag (Time-to-First-Token spike) and burns massive GPU resources.

---

### The Solution: Shared KV-Cache Architecture

If a model family is architected from day one with shared/projectable KV-cache dimensions (matching head dimensions, alignment, or sub-layer compatibility):

1. **Zero-Overhead Escalation:**
   * The small model generated the first 149 tokens. Their keys and values ($K, V$) are already sitting in memory.
   * When token 150 triggers high uncertainty, the system instantly hands off execution to the large model.
   * The large model **reads the existing KV-cache as-is** without recomputing a single past token. It seamlessly writes token 150 onwards.

2. **Instant Rollback on Uncertainty:**
   * If the 2B model starts hallucinating or hesitating on a critical fact (e.g., guessing a sequence number), the system rolls back 3 words.
   * Rollback requires no recalculation—just adjusting the cache pointer back by $N$ position IDs.
   * The 27B model immediately takes over from the exact rollback point.

3. **Ultra-Efficient Speculative Decoding:**
   * Normally, speculative decoding requires keeping two distinct caches in sync. 
   * With a unified KV structure, the small draft model and large verifier model operate on the same logical memory space, drastically reducing memory footprint and throughput latency.

---

### Real-World Analogy (For non-engineers)

Current multi-model routing is like an intern taking meeting notes. When they hit a question they can't answer, they have to hand their notes to the Senior Architect—who then has to re-read the entire 50-page transcript from page 1 before answering.

**Shared KV-Cache** is like the Senior Architect sitting right next to the intern, reading from the exact same open notebook in real-time. The moment the intern pauses, the architect simply takes the pen and continues writing the next sentence without missing a single beat.

---

### Key System Benefits
* **Zero TTFT Spike:** Invisible transition between draft and heavy models for the end-user.
* **Cost Reduction:** No double-processing of prefill tokens across model escalations.
* **Anti-Hallucination Guardrails:** Lowers compute costs by only running the large, expensive model when the small model explicitly signals uncertainty.

### Note
Published at Gemma 5 wishlist: https://github.com/google-deepmind/gemma/discussions/831#discussioncomment-20239726
