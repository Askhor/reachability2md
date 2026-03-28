---
title: Reducing Reachability on DAGs to Multiple Dispatch
author: J. Günthner
---

# Introduction

Reachability on a DAG $G$ shall not be further introduced past that
it is the question given two nodes $a,b \in G$, is there a directed
path from $a$ to $b$.

Multiple Dispatch (MD) however might need more introduction as the
formalisms for it are few and far between.

Let $T_i$ be DAGs, define
$$
\mathbf{T} := \prod_{1 ≤ i ≤ k} T_i
$$
This is another DAG. MD can now be viewed as a way to encode
a function $f: \mathbf{T} → S$ for a finite set $S$.

In general the function $f$ is specified in a different manner,
one which makes the analysis of schemes which implement it possible:
We define a method or implementation of $f$ to be an
element of $I :=\mathbf{T} × S$. The value of $f(x) = s$ iff
there exists $t$ such that $(t,s) \in I$ and there is no
$(t',s') \in I$ with $t' < t$ or there is a directed path from
$t'$ to $t$.

Note that this definition requires there to always be at least
one viable implementation, as $f$ is a total function. Also
this definition precludes any ambiguities, as a total function
cannot have multiple values.

This definition with the $T_i$ only allows for covariant
inheritance. We can however also support contravariant
inheritance by taking the transpose graph of the corresponding
$T_i$.

# Proof

Let us solve arbitrary reachability queries on a DAG $(G,E)$ using
just MD. First we define our type-graph $\mathbf T := G × G^\top$.

For the implementations we require G to be doubly-rooted with some
nodes $\bot$ and $\top$ which are minimum and maximum 
respectively. Now:
$$
    I := \{ (\top, \bot, 0) \} ∪ \{ (a,b,1) \mid (a,b) \in E \}
$$

The corresponding function $f$ is now $1$ iff there is a directed
path from a node $a$ to another node $b$.

First let us show that MD is indeed applicable to these 
implementations $I$. First, it there is always at least one
implementation for any $(a,b) \in E$, as $\top$ is the 
maximum of $G$ and $\bot$ is the maximum of $G^\top$.

Secondly we must prove unambiguity. For this we must assume that
$(\bot, \top) \not\in E$, as otherwise we would be defining
$f(\bot, \top) = 0 = 1$. Except for this minor addition to our
assumptions there can be no ambiguities as all other implementations
define the value of $f$ to be $1$ for all their descendants.

Now we can move on to show that the value of $f(a,b) = 1$ iff
there is a directed path from $a$ to $b$. If the value of $f(a,b) = 1$,
then there exists $(a', b') \in E$ such that $b'<b$ and $a<a'$ and hence
$a<b$. If instead $a<b$, then there must be $(a',b') \in E$ with
$b' < b$ and $a<a'$ and therefore $(a',b',1) \in I$ and $f(a,b) = 1$.
