 chess-engine
c++ chess engien


A chess engine built from scratch in **C++17**, focused on search efficiency, fast move generation, and positional evaluation.

Features
- Magic Bitboards for fast move generation.
- PeSTO evaluation with middlegame and endgame scoring.
- SEE for evaluating captures and exchanges.
- Advanced search algorithms: Alpha-Beta, PVS, LMR, and Quiescence Search.
- Zobrist Hashing and Transposition Tables.
- Five difficulty levels.

 Performance
- Depth 12 benchmark: **206 ms**.
- Tested with Perft: **4,865,609 nodes**.
- Finds tactical checkmates in testing.
- Approximately **300× faster than my Python version**.
- Tech Stack
C++17 · Bitboards · Alpha-Beta Pruning · Magic Bitboards

 Build
bash
g++ -O3 -march=native -std=c++17 -pthread -o chess engine.cpp
```

Built to explore how modern chess engines combine algorithms, optimization, and efficient data structures to play stronger chess.
