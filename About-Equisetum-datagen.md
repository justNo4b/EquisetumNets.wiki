Hopefully this would be helpfull for someone, so i am gonna describe Equisetum datagen process here.

### 1. Main points

Equisetum was and always have been self-generation engine.
The first data was generated using Drofa chess engine (basically HCE version of the Equisetum).
All current and future data generation is done using special datagen Equisetum branch:

https://github.com/justNo4b/Equisetum/tree/datagen_main
All relevant code is placed in `datagen.cc` and `datagen.h`

Datagen-related can be started using smth like `./Equisetum datagen 32` where number represent thread number.
At the point of writing, Equisetum uses 50%-50% generation, with:
* 50% of games starts from startpos + 8-9 random moves
* 50% of games starts from opening_book_fen + 4-5 random moves
* Currently fixed nodes 5000 soft-limit, 10000 hard-limit

### 2. Datagen tests - general procedure

Unless explicitly stated, the following conditions were used:
* Datagen tests are done in small chunks (about 200M of FENs) for main and test datagen.
* Than small net (768 -> 128x2 -> 1) was trained.
* Nets were put and tested in the same Equisetum binary.

### 3. Test performed:
## a. One of the first tests i have done - to see if removing pre-move-loop pruning helps with data
I dont really remember, but it should be removing LMP, SEE, and counter-move-history pruning.


Results:

Original data - 600M (Drofa_nnue8), no_pruning (Equisetum_dev) 530M positions

```
Score of Drofa_nnue8 vs Equisetum_dev: 227 - 155 - 243  [0.558] 625
Elo difference: 40.20 +/- 21.34
Finished match
```

## b. Using various books for data generation:
At that time:
* master was - 100% startpos + 8 random moves
* shallow book for datagen (50% book (380k unbiased pos) + 50% startpos) - IIRC book was done based on 4moves_noob or smth like this.
* shallow book for datagen (50% book (1M fens based on Pohl.pgn) + 50% startpos)
**Results:**
Tests were done locally, 5+0.05s on Ryzen 7950x

Balanced book to nobook (using Pohl.pgn )
```
Score of Equisetum_balanced vs Equisetum_nobook: 6549 - 6694 - 7247  [0.496] 20490
...      Equisetum_balanced playing White: 5122 - 1547 - 3577  [0.674] 10246
...      Equisetum_balanced playing Black: 1427 - 5147 - 3670  [0.318] 10244
...      White vs Black: 10269 - 2974 - 7247  [0.678] 20490
Elo difference: -2.5 +/- 3.8, LOS: 10.4 %, DrawRatio: 35.4 %
```

Unbalanced book to nobook (on Pohl.pgn)
```
Score of Equisetum_unbalanced vs Equisetum_nobook: 6734 - 6099 - 7167  [0.516] 20000
...      Equisetum_unbalanced playing White: 5190 - 1274 - 3536  [0.696] 10000
...      Equisetum_unbalanced playing Black: 1544 - 4825 - 3631  [0.336] 10000
...      White vs Black: 10015 - 2818 - 7167  [0.680] 20000
Elo difference: 11.0 +/- 3.9, LOS: 100.0 %, DrawRatio: 35.8 %
```
Unbalanced book to nobook (on 4moves_noob.epd)
```
Score of Equisetum_balanced vs Equisetum_nobook: 2853 - 2642 - 4495  [0.511] 9990
...      Equisetum_balanced playing White: 1475 - 1291 - 2229  [0.518] 4995
...      Equisetum_balanced playing Black: 1378 - 1351 - 2266  [0.503] 4995
...      White vs Black: 2826 - 2669 - 4495  [0.508] 9990
Elo difference: 7.3 +/- 5.0, LOS: 99.8 %, DrawRatio: 45.0 %
```

## c. Adjusting game results and score based on EGTB (only IN EGTB positions, results for game start positions were not adjusted)

```
Use special script to adjust eval and WDL on a TBs positions
Score of Equisetum_egtb vs Equisetum_book: 2004 - 1643 - 2016  [0.532] 5663
...      Equisetum_egtb playing White: 1542 - 343 - 948  [0.712] 2833
...      Equisetum_egtb playing Black: 462 - 1300 - 1068  [0.352] 2830
...      White vs Black: 2842 - 805 - 2016  [0.680] 5663
Elo difference: 22.2 +/- 7.3, LOS: 100.0 %, DrawRatio: 35.6 %
```

However it showed later no gain on full dataset. So this may be important, but only if dataset is small:
```
Elo   | -1.15 +- 3.40 (95%)
SPRT  | 8.0+0.08s Threads=1 Hash=8MB
LLR   | -2.96 (-2.94, 2.94) [0.00, 5.00]
Games | N: 16670 W: 4956 L: 5011 D: 6703
Penta | [380, 1985, 3639, 1972, 359]
http://chess.grantnet.us/test/35390/
```

## d. Using separate binary for datagen.
Prior to the run, Equisetum was SPSA'ed at 10000 fixed nodes:

http://chess.grantnet.us/tune/36712/

It showed improvement in both 10k and 5k fixed nodes play:

```
Elo   | 182.56 +- 24.79 (95%)
SPRT  | N=5000 Threads=1 Hash=8MB
LLR   | 4.58 (-2.94, 2.94) [0.00, 4.00]
http://chess.grantnet.us/test/37353/
``` 

```
Elo   | 146.45 +- 10.31 (95%)
Conf  | N=10000 Threads=1 Hash=8MB
Games | N: 4028 W: 2455 L: 851 D: 722
http://chess.grantnet.us/test/37355/
```
New binary showed both faster datagen rate (about 15%).
And better data

Results on equal time (180M vs 217M):
```
Elo   | 11.61 +- 5.87 (95%)
SPRT  | 20.0+0.20s Threads=1 Hash=8MB
LLR   | 2.98 (-2.94, 2.94) [0.00, 4.00]
http://chess.grantnet.us/test/37653/
```

Results on equal data (180M vs 180M):
```
Elo   | 12.23 +- 6.10 (95%)
SPRT  | 20.0+0.20s Threads=1 Hash=8MB
LLR   | 2.94 (-2.94, 2.94) [0.00, 4.00]
http://chess.grantnet.us/test/37654/
```











