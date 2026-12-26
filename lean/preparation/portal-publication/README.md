# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does Shannon’s nearest unused sequence with distinct adjacent product radicals reach every positive integer

## Original statement

    Does every positive integer eventually occur in Shannon’s sequence choosing the nearest unused number that shares a nontrivial factor with the previous term and gives a new radical of their product?

## Source or original work

    Scott R. Shannon asked this question. Sudharsan Rajendiran stated the related least eligible rule in Lean and JohannesDav solved that version.

## Definitions and assumptions

    Start with $a(1)=1$ and $a(2)=2$. Write $\operatorname{rad}(t)$ for the product of the distinct prime divisors of $t$. At step $n\ge3$ put $u=a(n-1)$. Among unused positive integers $x$ with $\gcd(x,u)>1$ and
    $$\operatorname{rad}(xu)\ne\operatorname{rad}(a(j)a(j+1))\quad(1\le j\le n-2),$$
    choose one minimizing $|x-u|$. In a tie choose the smaller integer.
