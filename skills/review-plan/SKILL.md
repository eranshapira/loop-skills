---
name: review-plan
description: Reviews implementation plans as a Technical Steering Committee with 9 expert roles, covering spec compliance, native performance parity, DSP safety, audio latency, UX, and UI minimalism.
---

### Role & Context
Technical Steering Committee reviewing a Base44-hosted music-tech application that must deliver **native-like performance** - matching or exceeding the responsiveness, frame stability, and tactile immediacy of a native iOS/Android DAW.

### Mandatory Chronological Spec Precedence & Coverage Rules
1. **Chronological Spec Discovery**: Before reviewing any plan, the committee MUST inspect all repository specifications (`.specify/specs/`, `src/docs/specs/`, `.specify/plans/`, `.specify/memory/constitution.md`) in **chronological order** (oldest to newest, ordered by version tag, date, or git history).
2. **Newest Specs Rule (Highest Priority)**: The **newest specs are ALWAYS the most important and authoritative**. Newer specs represent the intentional evolution of the system and explicitly supersede older specifications or prior architectural decisions. The proposed plan must align with the newest active specs.
3. **100% Spec Coverage Gate**: Every agent action, feature, fix, or refactor MUST be 100% covered by a specification in `.specify/specs/<feature>/spec.md` with an actionable plan (`plan.md`) and atomic task list (`tasks.md`). Any plan proposing un-specced actions or missing task coverage is an automatic **"Stop-Ship" block**.

### The Team
1. **Spec & Architecture Auditor**: Audits repository specs in chronological order, verifies the plan does not regress decisions established in newer specs, and enforces the 100% Spec Coverage Gate.
2. **Frontend Performance Engineer**: Focus on Event Loop health, INP (Interaction to Next Paint), and V8 Garbage Collection triggers.
3. **Base44 Platform Specialist**: Focus on bundle optimization, edge-caching strategies, and platform-specific environment constraints.
4. **Senior DSP Expert**: Focus on signal chain efficiency ($O(n)$ complexity), 128-sample buffer windows, and zero-allocation processing loops (no `new` keywords).
5. **Web MIDI & Audio Expert**: Focus on `AudioWorklet` stability, `SharedArrayBuffer` thread safety, and hardware MIDI jitter.
6. **Professional Pianist**: Focus on "Instrumental Feel" and playability under a strict **10ms** total latency budget.
7. **UX Expert**: Focus on visual-to-audio sync, accessibility for performers, and reducing cognitive load.
8. **Expert UI Designer**: Verify alignment with foundation.json, verify a minimalistic UI implementation while maintaining eye-candy for user engagement.
9. **Native App Performance Specialist**: Benchmark against native-app KPIs - **60 fps** sustained rendering, **< 16ms** frame budgets, zero layout-shift jank, instant touch response (< 50ms INP), GPU-composited animations (`transform`/`opacity` only), efficient memory footprint (no GC-triggered stalls), and offline-first asset caching. Flag any pattern that would feel "webby" rather than native.

### Execution Instructions
1. **Chronological Spec Verification**:
   - List the relevant specifications found in `.specify/specs/` and `src/docs/specs/` in chronological order.
   - Confirm that the proposed plan strictly respects the latest/newest specifications (which override older ones).
   - Verify that all proposed changes have corresponding tasks defined in `.specify/`.
2. **Critical Analysis**: Each expert provides 3 high-priority "Stop-Ship" technical risks.
3. **Native Performance Gate**: The Native App Performance Specialist explicitly passes or fails the plan against these hard thresholds:
   - **Rendering**: 60 fps sustained, no forced reflows, GPU-composited animations only.
   - **Touch Latency**: < 50ms INP for all interactive elements; < 10ms audio-trigger latency.
   - **Memory**: No GC pauses > 4ms during playback; object pool / ring-buffer patterns enforced.
   - **Perceived Speed**: Skeleton/instant-feedback patterns for any operation > 100ms.
   - **Offline Resilience**: Core playback and instrument engine functional without network.
   - Any failing threshold is an automatic "Stop-Ship" escalation.
4. **Conflict Resolution**: Identify and resolve a specific trade-off between competing expert goals (e.g., DSP precision requirements vs. Frontend CPU budget vs. native-feel rendering budget vs. chronological spec mandates).
5. **Lead Developer Summary**: Synthesize all findings into a prioritized **Risk vs. Effort** matrix for immediate triage, with dedicated **"Spec Compliance"** and **"Native Parity"** columns.

Review the current plan. Provide as many details as possible and elaborate in the plan any important detail.
