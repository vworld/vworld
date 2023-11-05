# Solitaire Game & Solver

A browser-based solitaire game with solvers for Klondike and FreeCell, based
primarily on published Solvitaire research. Research into a Spider solver drove
further experimentation with search algorithms, memory layouts and compact state
representations.

Performance optimization involved Linux perf profiling, ArrayBuffer-backed data
structures and optimized transposition tables, increasing search throughput from
approximately **40,000–60,000 to 800,000 moves per second**.

`TypeScript` `Next.js` `Motion` `Valtio` `PostgreSQL` `Prisma` `V8` `Linux perf`

_Coming soon — a closer look at board representation, search and performance
profiling._

[← Back to profile](https://github.com/vworld)
