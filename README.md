# Computational holography

**Can a local automaton on the surface of a sphere generate a three-dimensional world whose inhabitants could discover local laws of motion?**

Start with the surface as the entire persistent state. Advance it one tick, then ask what an observer at any voxel would see. The central research question is which regularities follow from limited storage, which come from the decoding rule, and which depend on the dynamics we choose.

This is a computational model. Success would establish a result about a class of discrete systems. Its relevance to physical spacetime is a separate question.

## Two ways to investigate the same system

- **Bottom-up.** Choose a surface rule and a decoder. Look for short, local laws that predict the decoded world across different seeds and sizes. This is the primary direction.
- **Top-down.** Specify admissible volumes and their dynamics independently. Construct a surface representation and prove it reproduces every admissible trajectory. Use this direction to check claims of completeness.

## Notation

For size $R$, let $B_R$ be the voxel domain and $S_R$ the storage surface. Write $N=|B_R|$ and $M=|S_R|$. Suppress the size index when clear. Use fixed finite alphabets $\Sigma$ and $\Gamma$ so a single cell cannot hide an arbitrarily large state.

| Symbol | Meaning |
|---|---|
| $s_t\in\Sigma^S$ | Surface state at tick $t$ |
| $x_t\in\Gamma^B$ | Decoded volume at tick $t$ |
| $G:\Sigma^S\to\Sigma^S$ | Synchronous surface update induced by a local rule $g$ |
| $D:\Sigma^S\to\Gamma^B$ | Decoder, with $D(s)(v)$ the value at voxel $v$ |
| $\mathcal A\subseteq\Gamma^B$ | Admissible volumes specified by independent constraints |
| $F:\mathcal A\to\mathcal A$ | Candidate volumetric law |
| $E:\mathcal A\to\Sigma^S$ | Optional encoder selecting a surface representation |

The automaton consists of the surface graph, alphabet, neighborhood and rule. $E(x)$ is one state of that automaton. A bottom-up simulation needs only

$$
s_{t+1}=G(s_t),\qquad x_t=D(s_t).
$$

## What must be proved?

For an exact realization of a specified bulk theory, require

$$
D(\Sigma^S)=\mathcal A,\qquad D\circ G=F\circ D.
$$

The first equality says every output is valid and every valid volume has a representation. The second says updating and decoding commute. By induction, for any encoder satisfying $D(E(x))=x$,

$$
D(G^t(E(x)))=F^t(x)\qquad (x\in\mathcal A,\ t\geq 0).
$$

The original one-step test $D(G(E(x)))=F(x)$ checks only the representatives chosen by $E$. If multiple surfaces decode identically, check that $D(s)=D(s')$ implies $D(G(s))=D(G(s'))$. Otherwise the visible present can have two different futures. Even when this test passes, a local bulk rule still needs a separate proof.

### What counts as information?

For binary cells, $M$ surface bits can select at most $2^M$ of the $2^N$ possible volumes. This limits how many worlds can occur. It says nothing about how orderly any one world looks.

A volume outside the decoder's image is **unrepresentable by that decoder**. It could contain a meaningful message. Conversely, a decoder that always returns zeros produces perfect regularity with no observable dynamics. We therefore test representability, predictability and the ability to transmit information separately.

## Experiment 1 · An exactly solvable automaton

Begin with a flat $L\times L$ periodic lattice and $H$ layers. This isolates the algebra before introducing spherical geometry. Each site stores one bit. Coordinates $i,j$ wrap modulo $L$, depth $k$ runs from $0$ to $H-1$, and $\oplus$ denotes XOR.

Define a local operator on a plane $u$ by

$$
(Tu)_{i,j}=u_{i,j}\oplus u_{i-1,j}\oplus u_{i,j-1}.
$$

| Component | Rule |
|---|---|
| Surface update | $G(s)=Ts$ |
| Decode | $x_0=s$ and $x_{k+1}=Tx_k$, where subscripts here denote depth |
| Encode | Read the top layer $E(x)=x_0$ |
| Independent validity check | Every voxel below the top XORed with its three parents equals zero |
| Bulk update | Apply $T$ simultaneously to each horizontal layer |

**Proof.** The parity checks determine each successive layer uniquely given the top. Thus every valid stack has exactly one surface representation. At depth $k$, decoding after a tick yields $T^k(Ts)$ and updating the decoded stack yields $T(T^ks)$. Both equal $T^{k+1}s$. There are exactly $2^{L^2}$ valid stacks for any positive height.

**First test vector.** For $L\geq 3$, start with a single one at $(0,0)$. The next layer has ones exactly at $(0,0),(1,0),(0,1)$. After one tick that pattern must also be the new top.

**Limitation.** Depth is a sequence of future surface states. A tick simply moves that sequence forward. This is a useful control for the verifier, but it gives no evidence of independent three-dimensional interactions. The parity law was built into the decoder.

## Experiment 2 · A voxel sphere

Use the integer ball $B_R=\{v\in\mathbb Z^3:\|v\|_2^2\leq R^2\}$. A voxel belongs to $S_R$ if any of its six face neighbors lies outside the ball. Connect distinct surface voxels at Chebyshev distance one, allowing diagonal contact. Check graph connectivity and record the degree distribution at each radius.

1. **Store two bits per surface site.** Interpret $(p,u)$ as the previous and current bit planes. Initialize both explicitly.
2. **Advance synchronously.** Set $G(p,u)=(u,p\oplus h(u))$. At each site let $h$ return one exactly when two or three adjacent sites are active in $u$. The inverse recovers $p$ by XORing the new second plane with $h$ of the new first plane.
3. **Decode inward.** Copy both planes to the shell. Assign each interior voxel its six-neighbor graph distance from the shell. In increasing distance order, XOR the values of all face neighbors one layer closer to the shell, separately for each bit. Every interior site has at least one such parent.
4. **Search for bulk dynamics.** For each interior voxel, record its local decoded neighborhood and its next value. Seek one rule shared across locations, seeds and radii. Start with radius one and increase only after recording a failure.

The visible shell makes the decoder injective, so the full volume determines its next state. **The open question is locality.** Two identical oriented neighborhoods with different next values rule out any deterministic, position-independent rule using only that neighborhood. Save the two seeds, coordinates, radius and tick as a reproducible counterexample. Passing finite tests does not prove locality.

## Verification and cost

- Exhaust all 512 seeds of the $3\times3$ flat model at height four. Compare a direct bulk update against decoding the updated surface, bit for bit. Flip a single non-top bit to test rejection.
- Sweep sphere radii $4,8,16,32$. Use isolated pulses, pulse pairs and seeded random states. Verify round trips through the inverse surface rule. Keep unseen seeds and radii for prediction tests.
- Compare the nonlinear rule with a linear neighbor XOR control and the inward decoder with a nearest-parent copy control. Track how a single changed bit spreads, whether two pulses interact, and whether a distant observer can recover a transmitted bit.
- Count persistent bits, temporary memory, work per tick, work per voxel query and work for full reconstruction separately. A bounded-degree surface update costs $O(R^2)$ work. Writing the full volume costs at least $\Omega(R^3)$ operations. Report any cached layers or precomputed geometry.

The first research milestone is a proof of a bounded-radius interior law for the sphere, or a reproducible counterexample for a specified neighborhood. A stronger negative result would exhibit counterexamples for every fixed radius as the ball grows.
