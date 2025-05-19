Hopefully this would be helpfull for someone, so i am gonna describe Equisetum datagen process here.

### 1. Main points

Equisetum was and always have been self-generation engine.
The first data was generated using Drofa chess engine (basically HCE version of the Equisetum).
All current and future data generation is done using special datagen Equisetum branch:

https://github.com/justNo4b/Equisetum/tree/datagen_main

Datagen-related can be started using smth like `./Equisetum datagen 32` where number represent thread number.
At the point of writing, Equisetum uses 50%-50% generation, with:
* 50% of games starts from startpos + 8-9 random moves
* 50% of games starts from opening_book_fen + 4-5 random moves

### 2. Datagen tests.
