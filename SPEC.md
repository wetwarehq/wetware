# wetware: a Lattice Kernel Between Hardware and Superintelligence

Models propose, the kernel joins and gates, hardware executes. No model output acts directly.

This spec composes parts that exist in separate repos; no single function runs all of `KERNEL` yet.

## Layers

| Layer | Contract | Repos |
|---|---|---|
| Superintelligence | untrusted proposer `mind(view) → Δ` | [minds](https://github.com/wetwarehq/minds) |
| **Kernel** | `⊑ ⊔ gate commit` | [disco-](https://github.com/wetwarehq/disco-) |
| Hardware | machine = constraint, medium = freedom | [machines](https://github.com/wetwarehq/machines), [media](https://github.com/wetwarehq/media) |

## State

- `L = (S, ⊑, ⊔, ⊥, ⊤)`: `⊥` is unknown, `⊤` is conflict. `⊔` is associative, commutative and idempotent.
- `G`: append-only `git/1` graph. Vertex and edge ids are BLAKE3 hashes. Join is union.
- `view(G)`: disposable; rebuilt by replaying the log from 0.
- `pins`: checks a human or the system sets. Proposers cannot edit them.

## Algorithm

```text
KERNEL(G, x, pins, policy):
  for event in queue:                    # one job at a time per scope
    Δ  ← parallel mind(view(G), event) for mind in route(event)
    x' ← FIX(x, Δ)
    if x' = REJECT: continue             # x and G unchanged
    if GATE(x', pins, policy) ≠ ok: log reason; continue
    G  ← COMMIT(G, x'); x ← x'
    act(x')                              # only after commit

FIX(x, Δ):
  F(s) = s ⊔ ⨆ Δ(s)                      # finite domain
  if F is not monotone: REJECT           # Z3, else direct check
  while F(x) ≠ x:
    y ← F(x)
    if y = ⊤ or not score(x) ≤ score(y): REJECT
    x ← y
  return x

score = (checks passed, critic utility, mutants killed)
        # ordered per component; the critic is fixed before the run

GATE(x, pins, policy):                   # first match wins
  mode = off                  → off
  a pin fails or throws       → pin_violation
  x is not complete           → incomplete
  support < minSupport        → insufficient_support
  loss ≥ maxLoss              → loss_threshold
  mode = shadow               → shadow_only
  otherwise                   → ok

COMMIT(G, Δ):
  G' ← G ∪ Δ
  refuse if ids collide, a reference is unknown,
         or an edge has min rank(target) ≤ max rank(source)
  return G'                              # acyclic by rank
```

`FIX` terminates: each step climbs strictly in a finite lattice.

## Invariants

1. **Fail closed.** Missing, truncated or unevaluable input never authorizes an action.
2. **Agreement is not truth.** Many minds agreeing shows consistency only.
3. **Disjoint writes.** Concurrent workers own separate scopes and meet only at `⊔`.
4. **No self-steering.** The kernel never rewrites its own gate, fleet config or host config.
5. **Correct by adding.** Errors are superseded, never erased.
6. **Name the boundary.** What cannot be computed raises an error, not a guess.
7. **Seal secrets.** X25519 + ML-KEM, then AES-256-GCM. This "lattice" is cryptographic, unrelated to `L`.

## Userland

| Repo | Role |
|---|---|
| muse | storyboard kanban |
| gate | Sydney wiki over HTTP and MCP |
| print | poster orders |
| nudge- | reminders |
| wallet-connect | wallets |
| bus-1167 | bus map |
| orch-principles | source of 1–3 |

Archived: helix-0 to helix-4 (append-only biology wiki), chroma, pharma.

## Falsify

The spec is wrong if join order changes a root, a rejected proposal changes `G`, a throwing pin passes, or replay gives a different view.
