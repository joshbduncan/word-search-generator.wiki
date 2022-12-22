All word search puzzles are built from the base `WordSearch` class.

```python
from word_search_generator import WordSearch
puzzle = WordSearch("dog pig cat")
```

**Arguments:**
* **words** - Word to be included in the puzzle.
* **level** - Difficulty level or potential directions for the puzzle words.
* **size** - Size of the puzzle in characters.
* **secret_words** - Secret words that will be in the puzzle but not included in the word list.
* **secret_level** - Difficulty level or potential word directions for 'secret' words.

### Words

All WordSearch puzzles are built from a list of words. Each word is an object based on the [`Word`](Word-Object) class.

Puzzle words can be defined during initialization or afterward using the `.add_words()` method. You can supply a string of words separated by spaces, commas, or new lines.

```pycon
>>> p = WordSearch()
>>> p.add_words("cat, bird, phish")
```

Have a typo, or just want to get rid of a particular word?

```pycon
>>> p.remove_words("phish")
>>> p.words()
{Word('BIRD', False), Word('CAT', False)}
```

Want to replace all of the words but keep the rest of your puzzle settings?

```pycon
>>> p.replace_words("plane, train, bus")
>>> p.words
{Word('BUS', False), Word('PLANE', False), Word('TRAIN', False)}
```


### Level

The level determines the difficulty level or potential word directions for a puzzle.

🍰 Too easy? Up the difficulty level.

```pycon
>>> puzzle.level = 3
>>> puzzle.show()
-----------------------
      WORD SEARCH
-----------------------
W H Q Z M N M B P L F W
K Y K P D O L V A I N I
R X V E I C J C Z L M A
E Z H J O G F B J I G V
L F D Y E K N O D Y X F
E T I U Z O M T A C I E
D Q G M L B P E E H S X
I X W O H O R S E N C D
C M U R A K M Y C P I N
W P Y I C T C X O Y A K
Q D O G R N V E P F V C
Z F A C B E L T R U T A

Find these words: CAT, DOG, DONKEY, GOAT, HORSE, PIG, SHEEP, TURTLE
* Words can go N, SW, NW, SE, E, NE, W, and S.

Answer Key: CAT W @ (10, 6), DOG E @ (2, 11), DONKEY W @ (9, 5), GOAT SE @ (3, 7), HORSE E @ (5, 8), PIG SE @ (4, 2), SHEEP W @ (11, 7), TURTLE W @ (11, 12)
```

ℹ️ You'll find preset numeric levels listed in [config.py](/src/word_search_generator/config.py), each with specific cardinal directions that words can travel.

You can also specify custom cardinal directions for your puzzle (e.g. N, NE, E, SE, S, SW, W, NW).

```pycon
>>> puzzle.directions = "NW,SW"
>>> puzzle.show()
-----------------------
      WORD SEARCH
-----------------------
O I Y O T F J F M R L R
K W R D C W E N G S H V
N P S W M K I S U M D P
E F A L O D T Z R O H D
X H Q P G U B U G O O B
J R C E R A S L H N H P
Q Y I T V H Z Y K Q I C
R W L T E P T E S G X F
A E A E A Q Y A R A L O
J H P Y C O P W C Y B D
A V I E L R G X U J G A
W C X H D I N V K L W Y

Find these words: CAT, DOG, DONKEY, GOAT, HORSE, PIG, SHEEP, TURTLE
* Words can go SW, and NW.

Answer Key: CAT NW @ (9, 10), DOG SW @ (11, 3), DONKEY SW @ (12, 4), GOAT NW @ (7, 11), HORSE NW @ (11, 6), PIG SW @ (12, 6), SHEEP SW @ (7, 6), TURTLE SW @ (7, 4)
```
😱 Still too easy? Go expert mode. [Works in the CLI too](#expert-mode-cli)!

```pycon
> from word_search_generator import WordSearch
> from word_search_generator.utils import get_random_words
> puzzle = WordSearch(secret_words=get_random_words(10), level=3,)
```

### Size