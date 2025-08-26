Word-Search-Generator works in your terminal too! 🙌

```
$ word-search dog cat pig
---------------------------
        WORD SEARCH
---------------------------
K A C X K S E F S R Y H Q Y
F L F I C Y M B C K Q U N C
Q M Y G N V P O Y P J B G J
E A I L Z H I K J D W N U S
P Q K F W X W S M V Z O V N
T A Z C O R O B N F M X Q T
B H D E M P S W G A S A G O
D R X V X H M U Y K U M B E
O V P D M K O P C P Z F Z O
G R W E R X D M N A S B P L
F T B D S G L P I G T O T U
H Z Y N K R V S E M D L B C
P S I A H X M G R J R W Z Q
M J V M D E Q W D V A T K A

Find these words: CAT, DOG, PIG
* Words can go NE, SE, S, and, E.

Answer Key: CAT SE @ (9, 9), DOG S @ (1, 8), PIG E @ (8, 11)
```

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
$ word-search works, from, the, cli, too -f CSV -o puzzle.csv
```

Generate a puzzle and **save as a pdf** with the solution puzzle included.

```
$ word-search works, from, the, cli, too -c -f PDF -o ~/Desktop/puzzle.pdf
```

Expert Mode

Really want to challenge yourself? Try this in the CLI. All words will be secret, just don't peek 🫣 at the key! Good luck!

```
$ word-search -rx 10 -l 3
```

ℹ️ You can also use words from a file...

```
$ word-search -i words.txt
```

This really came in handy for those kid's food menus I mentioned in the introduction. I was able to take a folder full of .txt documents with themed words and generate dozens of level 1 Word Search Puzzles at exactly 15 characters in size super fast...

```
$ for f in tools/sample_word_lists/word*.txt; do word-search -i "$f" -l 1 -s 15 -o $f.pdf; done
Puzzle saved: ~/.../words-5.txt.pdf
...
Puzzle saved: ~/.../words-50.txt.pdf
```

## CLI Help

```
$ word-search --help
usage: word-search [-h] [-i INPUT] [-c] [-d DIFFICULTY] [--examples]
                   [-f EXPORT_FORMAT] [-hk] [-lc]
                   [-im IMAGE_MASK | -m MASK_SHAPE] [--no-validators]
                   [-o OUTPUT] [-pm [MASK] | -pt [THEME]] [-r RANDOM] [-rall]
                   [-rx RANDOM_SECRET_WORDS] [-s SIZE] [--theme THEME]
                   [-x SECRET_WORDS] [-xd SECRET_DIFFICULTY]
                   [--sort-words | --no-sort-words] [--version]
                   [words ...]

Generate Word Search Puzzles! 

Valid Levels: -1, 1, 2, 3, 4, 5, 7, 8
Valid Directions: N, NE, E, SE, S, SW, W, NW
* Directions are to be provided as a comma-separated list.

positional arguments:
  words                 Words to include in the puzzle (default: stdin).

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Text file to load puzzle words from.
  -c, --cheat           Show the puzzle solution or include it within the `-o,
                        --output` file.
  -d DIFFICULTY, --difficulty DIFFICULTY, -l DIFFICULTY, --level DIFFICULTY
                        Difficulty level (numeric) or cardinal directions
                        puzzle words can go. See valid arguments above.
  --examples            Show extended usage examples and exit.
  -f EXPORT_FORMAT, --format EXPORT_FORMAT
                        Puzzle output format (choices: "csv", "json", "pdf").
  -hk, --hide-key       Hide the answer key from output.
  -lc, --lowercase      Output puzzle letters in lower (as opposed to the
                        UPPERCASE default).
  -im IMAGE_MASK, --image-mask IMAGE_MASK
                        Mask the puzzle to a provided image (accepts: BMP,
                        JPEG, PNG).
  -m MASK_SHAPE, --mask MASK_SHAPE
                        Mask the puzzle to a shape (choices: circle, club,
                        diamond, donut, fish, flower, heart, hexagon, octagon,
                        pentagon, spade, star5, star6, star8, tree, triangle).
  --no-validators       Disable default word validators.
  -o OUTPUT, --output OUTPUT
                        Output path for the saved puzzle.
  -pm [MASK], --preview-masks [MASK]
                        Preview a mask shape (give MASK), or all masks if none
                        is provided.
  -pt [THEME], --preview-themes [THEME]
                        Preview a theme word list (give THEME), or all word
                        lists if none is provided.
  -r RANDOM, --random RANDOM
                        Generate {n} random words to include in the puzzle.
  -rall, --require-all-words
                        Require all words to be placed by the generator. If
                        all words can't be placed, and exception will be
                        raised.
  -rx RANDOM_SECRET_WORDS, --random-secret-words RANDOM_SECRET_WORDS
                        Generate {n} random secret words to include in the
                        puzzle.
  -s SIZE, --size SIZE  5 <= size <= 50
  --theme THEME         Pick random words from a themed word list (choices:
                        amphibians, animals, art, automotive, birds, chess,
                        christmas, coastal, countries, desserts, dictionary,
                        dogs, elementary, elements, fish, fruits, geography,
                        greek_alphabet, greek_gods, halloween, history,
                        insects, kitchen, literature, math, meats, medicine,
                        mlb, mls, months, music, nba, nfl, nhl, pirates,
                        science, soccer_clubs, space, sports, technology,
                        trees, us_cities, us_holidays, us_states, vegetables,
                        wildlife, zodiac). Requires --random.
  -x SECRET_WORDS, --secret-words SECRET_WORDS
                        Secret bonus words not included in the word list.
  -xd SECRET_DIFFICULTY, --secret-difficulty SECRET_DIFFICULTY
                        Difficulty level (numeric) or cardinal directions
                        secret puzzle words can go. See valid arguments above.
  --sort-words          Sort word list and answer key alphabetically in output
                        (default: true).
  --no-sort-words       Maintain original word order for word list and answer
                        key in output.
  --version             show program's version number and exit

examples:
  word-search animals,tiger,shark -s 15
  word-search --random 30 --theme animals --cheat -f PDF -o puzzle.pdf
  word-search -i words.txt --size 20 --mask star5
  word-search --random 25 --theme coastal --secret-words wave,sand
  word-search --random 30 --theme automotive --difficulty 4 --cheat
  word-search --random 30 --theme sports --difficulty N,E,SW
```

### CLI Puzzle Masking

Word-Search-Generator has an extensive puzzle masking module. Unfortunately, it is beyond the scope of the CLI integration to implement all of the power of the masking module, but don't worry, I have included a bunch of [pre-built mask shapes](Pre-Built-Mask-Shapes) that can be applied with CLI arguments. You can see all of the available masks with the `-pm/--preview-masks` flag.
