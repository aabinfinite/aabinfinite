## NeoDig

**Finding compensatory pathways in yeast genetic interaction networks**

A yeast cell may tolerate losing either of two genes but grow much more slowly than expected when it loses both. NeoDig searches for this pattern across groups of genes. A concentration of negative interactions between two groups can point to pathways that compensate for one another.

NeoDig offers a **Gurobi-free alternative for between-pathway model (BPM) discovery**. Instead of relying on GIDEON’s Gurobi-based integer programming workflow, it uses tabu search to explore candidate gene groups. An optional Python extension calls Rust implementations of computationally intensive routines through PyO3, including tabu search, exact optimization, and gene queries.

In a benchmark on 32 small subproblems from GIDEON’s published network, the tabu search matched the optimal objective value certified by the HiGHS solver in all 32 cases.

## BeyondScreen

**A tabletop telepresence robot for the [2026–27 Stanford Center on Longevity Design Challenge](https://longevity.stanford.edu/design-challenge/)**

[![BeyondScreen tabletop robot and invitation candle](https://raw.githubusercontent.com/aabinfinite/beyondscreen/main/docs/assembled.png)](https://aabinfinite.github.io/beyondscreen/)

When a grandchild starts telling a story across the dinner table, a grandparent on a video call often has to ask someone to turn the phone. BeyondScreen puts that choice in the grandparent’s hands.

A candle lights up at home when the family gathers. With a tap on a tablet, the guest joins dinner through a phone mounted on a small robot. They can turn toward a speaker, raise a hand to join the conversation, or join a toast.

The interactive Three.js simulation lets visitors experience Sunday dinner from both sides of the call and see how a tap on the tablet becomes a physical gesture at the table.

[Try the 3D demo](https://aabinfinite.github.io/beyondscreen/) · [Watch the video](https://www.youtube.com/watch?v=TGskWqGYyWw) · [View source](https://github.com/aabinfinite/beyondscreen)
