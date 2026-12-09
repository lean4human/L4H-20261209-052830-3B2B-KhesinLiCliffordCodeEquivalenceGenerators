# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Khesin–Li Conjecture 6.3 on completeness of the six ZX operations for Clifford codes

## Original statement

    Let $k,n$ be nonnegative integers. Consider two full-rank Clifford encoder ZX diagrams, each with $k$ of labelled input vertices and $n$ of labelled output vertices, with no local gates on the free output edges at the endpoints.
    
    Suppose the two codes are equivalent in the sense of Definition 6.2. Is there a finite sequence of the following operations taking one diagram to the other?
    
    1. Locally complement at any vertex, toggling the edges between distinct neighbors of that vertex.
    2. Permute the output vertices.
    3. Permute the input vertices.
    4. Add one input row to a distinct input row of the input–output adjacency matrix over $\mathbb F_2$.
    5. Remove an edge between two input vertices, or insert it by the reverse operation.
    6. Apply single-qubit Clifford gates to the free output edges.

## Source or original work

    Andrey Boris Khesin and Alexander M. Li, Equivalence Classes of Quantum Error-Correcting Codes, arXiv:2406.12083v1 (17 June 2024), DOI 10.48550/arXiv.2406.12083. Section 6, Conjecture 6.3 and Definitions 6.1–6.2 on p. 17. The six moves and their reversibility are discussed on p. 18.

## Definitions and assumptions

    Use the graph-like representation with one zero-phase $Z$ spider per boundary wire and Hadamards on the internal edges. Intermediate diagrams can carry local Clifford gates on their free output edges. The sequence may be empty and the moves are reversible, as specified on p. 18.
    
    Definition 6.1 allows local complementation and local operations on free output edges. Definition 6.2 also allows output permutations and arbitrary unitaries on the inputs. In matrix semantics, the Clifford encoder of a graph $G$ has entries proportional to $M_G(y,x)=(-1)^{\sum_{\{a,b\}\in E(G)}z_a z_b}$, with $z=(x,y)$ the string of input and output bits. Full rank means that $M_G$ is injective. Local complementation acts by boundary local Cliffords on the graph state obtained by bending the input wires into outputs. Thus the code equivalence condition can be expressed by asking whether the ranges of the encoder matrices agree after an output permutation and a tensor product of local Cliffords on the outputs. The range accounts for arbitrary input unitaries because the full-rank encoder matrices can be normalized to isometries.
