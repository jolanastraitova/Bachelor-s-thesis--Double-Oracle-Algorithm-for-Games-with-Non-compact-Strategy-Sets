# Bachelor's Thesis – The Double Oracle Algorithm for Non-Compact Strategy Sets

This repository contains my bachelor's thesis written as part of the Bachelor's degree in General Mathematics at the Faculty of Mathematics and Physics, Charles University.

This is the revised version of the thesis, updated based on comments from the supervisor and reviewer.

## Abstract

The Double Oracle algorithm is a method for finding an equilibrium of a game. It works by repeatedly solving smaller versions of the original game and adding new strategies based on the players' best responses.

Convergence of the algorithm is known for infinite continuous two-player zero-sum games with compact strategy sets. This thesis studies whether the algorithm can be extended to games with non-compact strategy sets.

The main challenges are the existence of an equilibrium, the existence of best responses, and the convergence of sequences of probability measures.

Using results from existing literature, we give sufficient conditions for the existence of equilibria and best responses. We also prove a new result showing that, if one of the strategy sets is compact, the key conditions for these two existence results are equivalent.

## Structure of the Thesis

- **Chapter 1 – Introduction and Preliminaries:** Introduction to game theory, weak convergence of probability measures, correspondences, and related mathematical concepts.
- **Chapter 2 – The Double Oracle Algorithm:** Description of the algorithm for continuous games with compact strategy sets and the known convergence result.
- **Chapter 3 – Non-Compact Strategy Sets:** Study of the challenges caused by the lack of compactness, sufficient conditions for the existence of equilibria and best responses, and the main new results of the thesis.
- **Chapter 4 – Numerical Experiments:** A short discussion of attempts to run numerical experiments and the difficulties caused by global optimization.

## Main Topics

- Game theory
- Two-player continuous zero-sum games
- Double Oracle algorithm
- Non-compact strategy sets
- Probability measures and weak convergence
- Best responses and game equilibria
- Functional analysis and measure theory
