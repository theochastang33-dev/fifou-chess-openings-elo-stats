# Chess Opening Move Frequencies by Elo Rating (400 to 2000+)

![What Opponents Actually Play: 1000 vs. 2000+ Elo](./assets/lichess_blog_cover_en_1600x900.png)

Open-data sample comparing **what online chess players actually play at club and intermediate ratings (400–1599 Elo)** versus **advanced ratings (2000+ Elo)** across **10 classic chess openings**, measured on Lichess Rapid and Blitz games (positions with at least 500 games).

Curated from the empirical trees and benchmarks of **[Fifou Openings](https://fifouopenings.com)** and **[Fifou Training](https://training.fifouopenings.com)** (published by **MEI Group / FifouApp**), two free offline-capable iPhone, iPad, and Android chess apps calibrated to the real move frequencies and habits of your Elo bracket (400 to 2000+ Elo).

- **Complete 112-opening encyclopedia by Elo**: [English](https://fifouopenings.com/en/openings/) · [Français](https://fifouopenings.com/fr/ouvertures/) · [Español](https://fifouopenings.com/es/aperturas/)
- **2,000-position Human AI vs. Weakened Engine study**: [English](https://training.fifouopenings.com/en/play-chess-ai-at-your-elo-400-2000) · [Français](https://training.fifouopenings.com/fr/jouer-echecs-ia-vrai-elo-400-2000) · [Español](https://training.fifouopenings.com/es/jugar-ajedrez-ia-nivel-elo-400-2000)
- **Fifou Openings (Repertoire Trainer)**: [App Store (iOS)](https://apps.apple.com/app/id6828783151) · [Google Play (Android)](https://play.google.com/store/apps/details?id=com.fifouopenings)
- **Fifou Training (Play Human-Like Chess AI)**: [App Store (iOS)](https://apps.apple.com/app/id6831631397) · [Google Play (Android)](https://play.google.com/store/apps/details?id=com.fifoutraining)
- **Published Lichess.org Community Studies (`@Naatsh`)**:
  - [Book Theory vs. Reality: What 1000–1200 Elo Players Actually Play in the Italian](https://lichess.org/@/Naatsh/blog/book-theory-vs-reality-what-1000-1200-elo-players-actually-play-in-the-italian/NiRgV23h)
  - [Why "Weakened" Chess Engines Feel Fake: Testing Human-Trained AI vs. Nerfed Engines Across 2,000 Club Positions](https://lichess.org/@/Naatsh/blog/why-weakened-chess-engines-feel-fake-testing-human-trained-ai-vs-nerfed-engi/0feY1bLZ)
- **Machine-readable CC0 files in this repository**:
  - Opening frequencies: [`data/openings-by-elo.csv`](./data/openings-by-elo.csv) · [`data/openings-by-elo.json`](./data/openings-by-elo.json)
  - Human-calibrated AI vs. weakened engine benchmark: [`data/human-ai-vs-nerfed-engine.csv`](./data/human-ai-vs-nerfed-engine.csv) · [`data/human-ai-vs-nerfed-engine.json`](./data/human-ai-vs-nerfed-engine.json)

---

## Key Takeaway: 1000–1199 Elo vs. 2000+ Elo

Traditional opening books and grandmaster courses focus heavily on 2000+ Elo mainlines. However, real Rapid and Blitz game distributions show large structural shifts between **1000–1199 Elo** and **2000+ Elo** (for example, `3...h6` in the Italian Game reaches **17.2%** at 1000–1199 Elo before disappearing at 2000+ Elo):

| Opening (Starting Position) | Top Reply at 1000–1199 Elo | Top Reply at 2000+ Elo | Largest Shift (1000–1199 → 2000+) |
| :--- | :--- | :--- | :--- |
| [Italian Game](https://fifouopenings.com/en/openings/italian-game) (`1.e4 e5 2.Nf3 Nc6 3.Bc4`) | **3...Nf6** (30.6%) | **3...Nf6** (50%) | `3...Nf6`: 30.6% → 50% |
| [Ruy Lopez](https://fifouopenings.com/en/openings/ruy-lopez) (`1.e4 e5 2.Nf3 Nc6 3.Bb5`) | **3...d6** (28.8%) | **3...a6** (52.5%) | `3...a6`: 17.9% → 52.5% |
| [Sicilian Defense](https://fifouopenings.com/en/openings/sicilian-defense) (`1.e4 c5`) | **2.Nf3** (48.9%) | **2.Nf3** (65.5%) | `2.Nf3`: 48.9% → 65.5% |
| [Caro-Kann Defense](https://fifouopenings.com/en/openings/caro-kann-defense) (`1.e4 c6`) | **2.d4** (39.3%) | **2.d4** (67.8%) | `2.d4`: 39.3% → 67.8% |
| [French Defense](https://fifouopenings.com/en/openings/french-defense) (`1.e4 e6`) | **2.d4** (40.2%) | **2.d4** (72.6%) | `2.d4`: 40.2% → 72.6% |
| [Scotch Game](https://fifouopenings.com/en/openings/scotch-game) (`1.e4 e5 2.Nf3 Nc6 3.d4`) | **3...exd4** (78.2%) | **3...exd4** (95.7%) | `3...exd4`: 78.2% → 95.7% |
| [Vienna Game](https://fifouopenings.com/en/openings/vienna-game) (`1.e4 e5 2.Nc3`) | **2...Nc6** (37.6%) | **2...Nf6** (49%) | `2...Nf6`: 27.3% → 49% |
| [Queen’s Gambit Declined](https://fifouopenings.com/en/openings/queen-s-gambit-declined) (`1.d4 d5 2.c4 e6 3.Nc3`) | **3...Nf6** (49.3%) | **3...Nf6** (57.7%) | `3...Bb4`: 14.7% → – |
| [Slav Defense](https://fifouopenings.com/en/openings/slav-defense) (`1.d4 d5 2.c4 c6 3.Nc3`) | **3...Nf6** (47.3%) | **3...Nf6** (80.5%) | `3...Nf6`: 47.3% → 80.5% |
| [Queen’s Gambit Accepted](https://fifouopenings.com/en/openings/queen-s-gambit-accepted) (`1.d4 d5 2.c4 dxc4 3.e4`) | **3...e6** (22.7%) | **3...e5** (48.1%) | `3...e5`: 14.7% → 48.1% |

*(A dash `–` indicates a move played below the repertoire frequency threshold in that rating band.)*

---

## Detailed Move Frequencies Across 6 Elo Brackets (10 Classic Openings)

### 1. Italian Game (`1.e4 e5 2.Nf3 Nc6 3.Bc4`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Italian Game)](https://fifouopenings.com/en/openings/italian-game) · [Français (Partie italienne)](https://fifouopenings.com/fr/ouvertures/partie-italienne) · [Español (Apertura italiana)](https://fifouopenings.com/es/aperturas/apertura-italiana)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...Nf6`** | 41.2% | 35.8% | **30.6%** | 29.9% | 34.2% | **50%** |
| **`3...Bc5`** | 23.3% | 25.3% | **30.4%** | 34.1% | 38.8% | **39.3%** |
| **`3...h6`** | 9.9% | 16.6% | **17.2%** | 12.9% | 6% | **–** |
| **`3...d6`** | 6.8% | 6.6% | **7.2%** | 7.4% | 5.9% | **–** |
| **`3...Be7`** | – | – | **–** | – | 6.1% | **–** |

### 2. Ruy Lopez (`1.e4 e5 2.Nf3 Nc6 3.Bb5`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Ruy Lopez)](https://fifouopenings.com/en/openings/ruy-lopez) · [Français (Partie espagnole)](https://fifouopenings.com/fr/ouvertures/partie-espagnole) · [Español (Apertura española)](https://fifouopenings.com/es/aperturas/apertura-espanola)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...d6`** | 9.9% | 18.9% | **28.8%** | 29.3% | 18.3% | **–** |
| **`3...a6`** | 24.2% | 19.3% | **17.9%** | 21.2% | 33.9% | **52.5%** |
| **`3...Nf6`** | 31.8% | 24.8% | **17.1%** | 15.4% | 16.2% | **28.3%** |
| **`3...Bc5`** | 10.8% | 11.1% | **12%** | 13.4% | 14.9% | **–** |
| **`3...Nge7`** | – | 5.5% | **7.2%** | 6.3% | – | **–** |
| **`3...Nd4`** | 5.3% | 6.3% | **5.9%** | 5.3% | – | **–** |
| **`3...f5`** | – | – | **–** | – | – | **5.2%** |

### 3. Sicilian Defense (`1.e4 c5`)

- **Repertoire side**: Black
- **Full interactive trees & move explanations**: [English (Sicilian Defense)](https://fifouopenings.com/en/openings/sicilian-defense) · [Français (Défense sicilienne)](https://fifouopenings.com/fr/ouvertures/defense-sicilienne) · [Español (Defensa siciliana)](https://fifouopenings.com/es/aperturas/defensa-siciliana)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2.Nf3`** | 33.1% | 42.9% | **48.9%** | 51.2% | 54.9% | **65.5%** |
| **`2.Bc4`** | 18.4% | 17.7% | **15%** | 11.2% | 5.8% | **–** |
| **`2.d4`** | 12% | 10.7% | **8.2%** | 7.7% | 8% | **6.1%** |
| **`2.Nc3`** | 10.7% | 8.3% | **7.6%** | 8% | 10.4% | **13.1%** |
| **`2.c3`** | – | – | **6%** | 6.9% | 7.6% | **7.1%** |
| **`2.f4`** | – | – | **–** | 6.5% | 5.5% | **–** |

### 4. Caro-Kann Defense (`1.e4 c6`)

- **Repertoire side**: Black
- **Full interactive trees & move explanations**: [English (Caro-Kann Defense)](https://fifouopenings.com/en/openings/caro-kann-defense) · [Français (Défense Caro-Kann)](https://fifouopenings.com/fr/ouvertures/defense-caro-kann) · [Español (Defensa Caro-Kann)](https://fifouopenings.com/es/aperturas/defensa-caro-kann)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2.d4`** | 28.9% | 34.7% | **39.3%** | 43.9% | 55% | **67.8%** |
| **`2.Nf3`** | 29% | 32.3% | **31.8%** | 29% | 21.7% | **13.2%** |
| **`2.Bc4`** | 13.8% | 11.8% | **9.5%** | 6.9% | – | **–** |
| **`2.Nc3`** | 9.2% | 7.3% | **6.6%** | 6.8% | 7.6% | **8.7%** |
| **`2.f4`** | – | – | **–** | 5.2% | – | **–** |

### 5. French Defense (`1.e4 e6`)

- **Repertoire side**: Black
- **Full interactive trees & move explanations**: [English (French Defense)](https://fifouopenings.com/en/openings/french-defense) · [Français (Défense française)](https://fifouopenings.com/fr/ouvertures/defense-francaise) · [Español (Defensa francesa)](https://fifouopenings.com/es/aperturas/defensa-francesa)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2.d4`** | 25.6% | 33% | **40.2%** | 45.3% | 56.8% | **72.6%** |
| **`2.Nf3`** | 34.2% | 35.2% | **32.3%** | 28.7% | 21% | **9.9%** |
| **`2.Bc4`** | 8.4% | 7.3% | **6.3%** | – | – | **–** |
| **`2.Nc3`** | 8.4% | 6.8% | **6.2%** | 5.9% | 5.5% | **–** |
| **`2.e5`** | 5.6% | 5.3% | **–** | – | – | **–** |
| **`2.f4`** | – | – | **–** | 5.8% | – | **–** |
| **`2.d3`** | – | – | **–** | – | – | **5.9%** |

### 6. Scotch Game (`1.e4 e5 2.Nf3 Nc6 3.d4`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Scotch Game)](https://fifouopenings.com/en/openings/scotch-game) · [Français (Partie écossaise)](https://fifouopenings.com/fr/ouvertures/partie-ecossaise) · [Español (Apertura escocesa)](https://fifouopenings.com/es/aperturas/apertura-escocesa)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...exd4`** | 45% | 61.8% | **78.2%** | 84.2% | 88.6% | **95.7%** |
| **`3...d6`** | 15.4% | 11.9% | **7.4%** | 5.7% | – | **–** |
| **`3...Nf6`** | 11.1% | 6.5% | **–** | – | – | **–** |
| **`3...f6`** | 7.2% | – | **–** | – | – | **–** |
| **`3...d5`** | 5.7% | – | **–** | – | – | **–** |

### 7. Vienna Game (`1.e4 e5 2.Nc3`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Vienna Game)](https://fifouopenings.com/en/openings/vienna-game) · [Français (Partie viennoise)](https://fifouopenings.com/fr/ouvertures/partie-viennoise) · [Español (Apertura vienesa)](https://fifouopenings.com/es/aperturas/apertura-vienesa)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2...Nc6`** | 26.6% | 32.2% | **37.6%** | 39.8% | 43.1% | **39.7%** |
| **`2...Nf6`** | 34.4% | 31.7% | **27.3%** | 26.7% | 29.9% | **49%** |
| **`2...d6`** | 7.9% | 9.1% | **11.2%** | 11.7% | 9.6% | **–** |
| **`2...Bc5`** | 10.7% | 9.6% | **9.9%** | 9.8% | 8.1% | **–** |

### 8. Queen’s Gambit Declined (`1.d4 d5 2.c4 e6 3.Nc3`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Queen’s Gambit Declined)](https://fifouopenings.com/en/openings/queen-s-gambit-declined) · [Français (Gambit dame refusé)](https://fifouopenings.com/fr/ouvertures/gambit-dame-refuse) · [Español (Gambito de dama rehusado)](https://fifouopenings.com/es/aperturas/gambito-de-dama-rehusado)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...Nf6`** | 30.7% | 41.2% | **49.3%** | 55.2% | 60.5% | **57.7%** |
| **`3...Bb4`** | 11.8% | 14.4% | **14.7%** | 11.6% | 5.7% | **–** |
| **`3...dxc4`** | 24.8% | 16.9% | **10.9%** | 8.1% | – | **–** |
| **`3...c5`** | 8.1% | 10% | **8.7%** | 6.4% | 5.1% | **9.4%** |
| **`3...c6`** | 7.9% | 7.4% | **8.6%** | 11.2% | 15.1% | **12.3%** |
| **`3...Nc6`** | 9.6% | – | **–** | – | – | **–** |
| **`3...Be7`** | – | – | **–** | – | – | **6%** |

### 9. Slav Defense (`1.d4 d5 2.c4 c6 3.Nc3`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Slav Defense)](https://fifouopenings.com/en/openings/slav-defense) · [Français (Défense slave)](https://fifouopenings.com/fr/ouvertures/defense-slave) · [Español (Defensa eslava)](https://fifouopenings.com/es/aperturas/defensa-eslava)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...Nf6`** | 38.7% | 44.5% | **47.3%** | 51.9% | 64.1% | **80.5%** |
| **`3...Bf5`** | 12.5% | 18.6% | **20.2%** | 16.5% | 7.3% | **–** |
| **`3...e6`** | 14.8% | 15.2% | **16.6%** | 17.4% | 17.5% | **10.9%** |
| **`3...dxc4`** | 20.9% | 12.7% | **8.1%** | 7% | 5.7% | **–** |

### 10. Queen’s Gambit Accepted (`1.d4 d5 2.c4 dxc4 3.e4`)

- **Repertoire side**: White
- **Full interactive trees & move explanations**: [English (Queen’s Gambit Accepted)](https://fifouopenings.com/en/openings/queen-s-gambit-accepted) · [Français (Gambit dame accepté)](https://fifouopenings.com/fr/ouvertures/gambit-dame-accepte) · [Español (Gambito de dama aceptado)](https://fifouopenings.com/es/aperturas/gambito-de-dama-aceptado)

| Opponent Reply | 400–699 Elo | 700–999 Elo | 1000–1199 Elo | 1200–1599 Elo | 1600–1999 Elo | 2000+ Elo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`3...e6`** | 15.5% | 18.8% | **22.7%** | 23.5% | 17.3% | **–** |
| **`3...b5`** | 11.3% | 18.9% | **20.4%** | 17.7% | 14% | **15.3%** |
| **`3...e5`** | 9.8% | 12.3% | **14.7%** | 17.3% | 28.9% | **48.1%** |
| **`3...Nc6`** | 24.2% | 18.5% | **14.6%** | 12.8% | 9.3% | **6.8%** |
| **`3...Nf6`** | 22.4% | 17.4% | **14.1%** | 13.5% | 13.8% | **16.8%** |
| **`3...c5`** | – | – | **–** | – | 5.5% | **8.1%** |

---

## Part 2 — Human-Calibrated Chess AI vs. Weakened Classical Engines (2,000-Position Benchmark)

![Human-Trained AI vs Weakened Engines](./assets/lichess_blog_cover_2_en_1600x900.png)

When club players practice against traditional chess engines "weakened" to 600, 900, or 1300 Elo (via artificial depth limits or random noise), the game rarely feels human: the engine plays ten strong positional moves in a row and suddenly hangs a piece for no reason.

To quantify this gap, we evaluated **2,000 real opening-to-middlegame positions** (500 positions per Elo band from `400–699` to `1200–1599`), comparing:
1. **Human-Calibrated AI** ([Fifou Training](https://training.fifouopenings.com), combining empirical Lichess Elo opening books with **Maia 2** human-trained neural networks).
2. **Weakened Classical Engine** (depth/skill-limited minimax engine calibrated to the same nominal Elo).

### Empirical Move Agreement With Real Human Players

| Rating Band | Positions Tested | Human-Calibrated AI (Top-1 Human Move) | Human-Calibrated AI (Top-3 Human) | Weakened Engine (Top-1 Human Move) | Weakened Engine (Top-3 Human) | Top-1 Realism Gain |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`400–699 Elo`** | 500 | **69.4%** | 86.4% | 35.4% | 55.0% | **+34.0 pts** |
| **`700–999 Elo`** | 500 | **72.4%** | 81.8% | 37.8% | 49.2% | **+34.6 pts** |
| **`1000–1199 Elo`** | 500 | **71.8%** | 81.6% | 38.8% | 52.8% | **+33.0 pts** |
| **`1200–1599 Elo`** | 500 | **70.2%** | 79.0% | 39.4% | 51.6% | **+30.8 pts** |

### Sample Real-Position Disagreements (`data/human-ai-vs-nerfed-engine.json`)

- **1200–1599 Elo** (`r1bqkbnr/ppp2ppp/2n5/3p4/3Pp3/2PBP3/PP3PPP/RNBQK1NR w KQkq - 0 1`): With the `d3` bishop hit by `...e4`, **76% of real humans play `Bc2`** to keep attacking diagonals toward `h7`—matched by the human-calibrated AI—whereas the weakened engine retreats passively with **`Bf1`**.
- **1000–1199 Elo** (`rn1qkb1r/1bp2ppp/p3pn2/1p6/3P4/2NBPN2/PP3PPP/R1BQK2R w KQkq - 0 1`): **61% of real humans castle (`O-O`)**, whereas the weakened engine plays the artificial **`Qe2`**.
- **400–699 Elo** (`r1b1kb1r/ppB2ppp/2n1pn2/3p4/3P4/8/PPP1PPPP/R2QKBNR b KQkq - 0 1`): Real beginners develop with check (**`Bb4+`**, 35% top choice), whereas the weakened engine plays **`...e5`** ignoring king-check intuition.

---

## Methodology & Data Source

1. **Source games**: Derived from the [Lichess Open Database](https://database.lichess.org/) (CC0 public domain), filtered to **Rapid and Blitz** time controls on positions with **at least 500 recorded games** per rating band.
2. **Rating brackets**: `400–699`, `700–999`, `1000–1199`, `1200–1599`, `1600–1999`, and `2000+` Lichess rating.
3. **Practical application in the Fifou Ecosystem (MEI Group / FifouApp)**:
   - **[Fifou Openings](https://fifouopenings.com)** (free on iOS & Android, offline Stockfish 17): builds and drills your White & Black opening repertoire against the real reply frequencies of your Elo, with plain-language explanations on every move.
   - **[Fifou Training](https://training.fifouopenings.com)** (free on iOS & Android, 100% offline Maia 2 + Stockfish 17): lets you play out complete games from 400 to 2000 Elo against a human-like AI, then explains every mistake in plain words and lets you replay blunders in *"My Mistakes"*.

---

## Résumé en français / Resumen en español

- **Français** : Ce dépôt Open-Data (CC0) réunit (1) les fréquences réelles de réponses entre **400 et 2000+ Elo** dans les ouvertures classiques et (2) un benchmark sur **2 000 positions réelles** montrant qu'une IA calibrée sur l'humain (**~71 %** d'accord avec le coup humain n°1) surpasse nettement un moteur classique bridé (**~38 %**). Retrouvez **[Fifou Openings](https://fifouopenings.com/fr/)** ([App Store](https://apps.apple.com/app/id6828783151) · [Google Play](https://play.google.com/store/apps/details?id=com.fifouopenings)) pour travailler votre répertoire et **[Fifou Training](https://training.fifouopenings.com/fr/)** ([App Store](https://apps.apple.com/app/id6831631397) · [Google Play](https://play.google.com/store/apps/details?id=com.fifoutraining)) pour jouer des parties complètes contre une IA humaine de votre Elo.
- **Español** : Este repositorio Open-Data (CC0) reúne (1) las frecuencias reales de respuesta entre **400 y 2000+ Elo** en aperturas clásicas y (2) un estudio sobre **2000 posiciones reales** donde la IA calibrada al juego humano (**~71 %** de coincidencia Top-1) supera ampliamente a un motor clásico limitado (**~38 %**). Descubre **[Fifou Openings](https://fifouopenings.com/es/)** ([App Store](https://apps.apple.com/app/id6828783151) · [Google Play](https://play.google.com/store/apps/details?id=com.fifouopenings)) y **[Fifou Training](https://training.fifouopenings.com/es/)** ([App Store](https://apps.apple.com/app/id6831631397) · [Google Play](https://play.google.com/store/apps/details?id=com.fifoutraining)).

## License & Citation

Released under **CC0 1.0 Universal (Public Domain Dedication)**, consistent with the upstream Lichess Open Database. Attribution to **[Fifou Openings](https://fifouopenings.com)** & **[Fifou Training](https://training.fifouopenings.com)** (MEI Group / FifouApp) is appreciated when citing these tables.
