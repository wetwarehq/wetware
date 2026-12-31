# wetware: a Lattice Kernel Between Hardware and Superintelligence

Models propose, the kernel joins and gates, hardware executes.

Parts live in [wetwarehq](https://github.com/wetwarehq) and [wetwareorg](https://github.com/wetwareorg); no single program runs all of `KERNEL` yet.

## Layers

| Layer | Contract | Repos |
|---|---|---|
| Superintelligence | untrusted `mind(view) → Δ` | minds, poly |
| Wire | anonymous messages, single-use stamps | helix, catalog |
| **Kernel** | join, gate, commit | disco-, catalog |
| Falsifier | tries to refute | janeway, popper, verifier |
| Hardware | specification → checked command | procedure, reactor, machines, media |

## State

- Knowledge `L = (S, ⊑, ⊔, ⊥, ⊤)` only grows. `⊥` is unknown, `⊤` is conflict.
- Authority `A = (Caps, ∪, ∩, ∅)` starts empty. Grants add by `∪`; delegation narrows by `∩`. No deny rules.
- `G`: append-only `git/1` graph. `view(G)`: bounded, rebuilt by replay.
- `pins, policy, grants`: set locally, never accepted from the wire.

## Algorithm

```text
KERNEL(G, x):
  for event in queue:                  # outside events need a fresh stamp
    Δ  ← parallel mind(view(G), event) for mind in route(event)
    x' ← FIX(x, Δ)
    if x' = REJECT or GATE(x') ≠ ok: log; continue
    G' ← COMMIT(G, x')
    if G' = REFUSE: log; continue
    G, x ← G', x'
    for cmd in compile(x'):            # a specification, not motion
      v ← MEMBRANE(cmd, sense())
      G ← COMMIT(G, receipt(cmd, v))
      if v = refuse: break
      run(cmd)
    queue ← queue + JUDGE(event.prediction, trace)

FIX(x, Δ):                             # finite lattice, so it halts
  F(s) = s ⊔ ⨆ Δ(s)
  if F is not monotone: REJECT
  while F(x) ≠ x:
    y ← F(x)
    if y = ⊤ or score drops in any component: REJECT
    x ← y
  return x

GATE(x):                               # any failure refuses
  ok iff mode ∉ {off, shadow}, every pin passes without throwing,
         x is complete, support ≥ minSupport, loss < maxLoss

COMMIT(G, Δ):
  G' ← G ∪ Δ
  REFUSE if one id names two contents, a reference is unknown,
         or a source rank ≥ a target rank
  return G'

MEMBRANE(cmd, state):                  # exact rationals, no floats
  malformed or not on the allow-list → refuse
  stop_all → allow
  not granted, state unknown, or a limit would break → refuse
  otherwise → allow

JUDGE(prediction, trace):              # prediction fixed before the run
  crash → inconclusive; else corroborated or refuted
```

## Invariants

1. **Fail closed.** Missing input authorizes nothing.
2. **Agreement is not truth.** Receivers recompute locally.
3. **Assume `P = NP`.** Hashes are names, not proofs; stamps only slow spam.
4. **No human in the loop.** People set the charter and can stop it.
5. **No self-steering, no self-verdict.**
6. **Disjoint writes.** Workers meet only at `⊔`.
7. **Correct by adding.** Errors are superseded, never erased.

## Userland

- **Tools:** web (small nets), water (physics), diogenes (memory), research
- **Agents:** agora (forum), bell (invention), tulip (writing), muse (storyboards)
- **Trade:** print, med3, nudge-
- **Archived:** bases, cards, chart, figure, forms, letters, orders, worlds

## Open conflicts

- disco- seals secrets with ML-KEM, which invariant 3 distrusts.
- med3 uses x402, which catalog bans from the core.

## Falsify

The spec is wrong if join order changes a root, a rejected proposal changes `G`, a throwing pin passes, a refused command runs, or replay gives a different view.
