## Checkerboard Puzzle Mask

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import CompoundMask, Rectangle
>>> puzzle_size = 25
>>> grid_size = 5
>>> p = WordSearch(size=puzzle_size, level=3)
>>> p.random_words(25)
>>> m = CompoundMask()
>>> for x in range(0, puzzle_size, grid_size):
>>>     for y in range(0, puzzle_size, grid_size):
>>>         if (x // grid_size) % 2 == 0 and (y // 2) % grid_size == 0:
>>>             m.add_mask(Rectangle(grid_size, grid_size, origin=(x, y), method=3))
>>>         if (x // grid_size) % 2 != 0 and (y // 2) % grid_size != 0:
>>>             m.add_mask(Rectangle(grid_size, grid_size, origin=(x, y), method=3))
>>> p.apply_mask(m)
>>> p.show()
-------------------------------------------------
                   WORD SEARCH
-------------------------------------------------
          T M X B C           L Y J Y C
          J R F O E           O T D R Q
          F S M K C           E W E L V
          M P R A B           G C J K G
          A V Z T P           J X W A R
G E L W N           O C G H L           A D K F V
S R H Y A           R A D I O           V M U P B
V N F T M           Z U F T A           N C S Q F
Y E M A G           S O V L Y           O A E I H
X W D E I           E D I S V           L N S M U
          R E U H I           W M O D R
          W V R G N           R K F E C
          E E Q U L           L J A E R
          L R X O N           F Y C P S
          L U E T K           T G T F U
R I W T H           Z S U W N           N O S T W
Y V S A N           H Y J P A           C M V R H
D I Z B M           S Q L T V           Y W I M J
L G V L X           E K A N W           H T J P H
S W H K O           G C J F E           E M A I T
          V W X H U           D E B F R
          P E F B Z           S D N U G
          N S V Y D           L B U M F
          R A D A U           U T O S D
          K G U Q B           O R D E R

Find these words: COMPANY, DEEP, EVER, FACT, GAME, GUN, LIST, LOVE, MARKET, ORDER, RADIO, SIDE, SON, SUDDENLY, THE, TOUGH, WELL, WRITER
* Words can go SW, NE, NW, S, W, N, SE, and, E.

Answer Key: COMPANY SW @ (10, 1), DEEP S @ (19, 11), EVER S @ (7, 11), FACT S @ (18, 12), GAME W @ (5, 9), GUN W @ (20, 22), LIST NE @ (1, 19), LOVE SE @ (4, 19), MARKET NW @ (22, 7), ORDER E @ (16, 25), RADIO E @ (11, 7), SIDE W @ (14, 10), SON W @ (23, 16), SUDDENLY NW @ (19, 24), THE NW @ (4, 8), TOUGH N @ (9, 15), WELL S @ (6, 12), WRITER SW @ (25, 16)
```

## CLI Integration

You can play or quick game or do some pretty impressive things with the Word-Search-Generator [CLI Integration](Command-Line-Interface-(CLI)).

Generate a puzzle.

```
$ word-search works, from, the, cli, too
```
Generate a puzzle **20 characters wide** with **difficulty level 1**.

```
$ word-search works, from, the, cli, too -l 1 -s 20
```
Generate a puzzle with **10 random dictionary words**.

```
$ word-search -r 10
```
Generate a puzzle and **save as a csv**.

```
$ word-search works, from, the, cli, too -o puzzle.csv
```
Generate a puzzle and **save as a pdf** with the solution puzzle included.

```
$ word-search works, from, the, cli, too -o ~/Desktop/puzzle.pdf -c
```
ℹ️ You can also use words from a file...

```
$ cat words.txt | word-search
```

This really came in handy for those kid's food menus I mentioned in the introduction. I was able to take a folder full of .txt documents with themed words and generate dozens of level 1 Word Search Puzzles at exactly 15 characters in size super fast...

```
$ for f in tools/sample_word_lists/word*.txt; do word-search "$(cat $f)" -l 1 -s 15 -o $f.pdf; done
Puzzle saved: ~/.../words-5.txt.pdf
...
Puzzle saved: ~/.../words-50.txt.pdf
```

### CLI Expert Mode

Really want to challenge yourself? Try this in the CLI. All words will be secret, just don't peek 🫣 at the key! Good luck!

```bash
$ word-search -rx 10 -l 3
-------------------
    WORD SEARCH
-------------------
M Y C K R E H T I E
I D A E R I G D G Y
N K H O K B N R S T
D J A V F H I E H G
G S R G T D H C B W
P N P W Q T T E V F
A V O T L U Y N M O
U R N O C P N T A U
G X C H K E A Q J R
M I D U N I W R O H

Find these words: <ALL SECRET WORDS>
* Words can go W, SW, NW, SE, E, N, NE, and S.

Answer Key: *ANYTHING N @ (7, 9), *EITHER W @ (10, 1), *FOUR S @ (10, 6), *GROWTH NE @ (1, 9), *HOT N @ (4, 9), *MIND S @ (1, 1), *PERFORMANCE None @ None, *PUT N @ (6, 8), *READ W @ (5, 2), *RECENT S @ (8, 3)
```