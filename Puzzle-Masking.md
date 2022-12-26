Puzzle masks allow you to "mask" areas of a WordSearch puzzle, making those areas inactive for placing characters. There are many mask types but they all inherit from the base `Mask` object [(full API)](WordSearch-Object).

* [Bitmap](#bitmap)
* [Compound](#compound)
* [Ellipse](#ellipse)
* [Image](#image)
* [Polygon](#polygon)
* [Rectangle](#rectangle)
* [Regular Polygon](#regular-polygon)

The base mask class only has a few key properties, `Mask.method` and `Mask.static`.

## Mask().method

`Mask.method` determines how the mask is applied to the puzzle.

To best understand `Mask.method`, let me show what a sample mask looks like.

```pycon
>>> from word_search_generator.mask import Ellipse
>>> mask = Ellipse(11, 5)
>>> mask.generate(11)
>>> mask.show()
# # # # # # # # # # #
# # # # # # # # # # #
# # # # # # # # # # #
# # * * * * * * * # #
* * * * * * * * * * *
* * * * * * * * * * *
* * * * * * * * * * *
# # * * * * * * * # #
# # # # # # # # # # #
# # # # # # # # # # #
# # # # # # # # # # #
```

As you can see in the output above, a mask (no matter the type) is made up of `ACTIVE` (\*) and `INACTIVE` (#) spaces. `ACTIVE` (\*) spaces will "act" on a puzzle depending on the `Mask.method`. If it helps, in the physical world, the above mask would be a square with an oval shape cut out of the middle, masking all of the areas marked `INACTIVE` (#), and revealing all of the areas marked `ACTIVE` (\*).

### Method Types

**(1) Standard:** All `INACTIVE` (#) spaces from the mask will deactivate corresponding spaces on the current puzzle, intersecting with any previously applied masks.

```pycon
>>> puzzle = WordSearch("dog cat pig", size=15)
>>> puzzle.apply_mask(Ellipse(15, 7))
>>> puzzle.show_mask()
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # * * * * * * * # # # #
# * * * * * * * * * * * * * #
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
# * * * * * * * * * * * * * #
# # # # * * * * * * * # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
>>> puzzle.apply_mask(Ellipse(7, 15, method=1))
>>> puzzle.show_mask()
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # * * * * * * * # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
```

Using the default standard method (`method=1`) on the second vertical oval mask, you can see that it interacts with the previous mask so only intersecting/overlapping areas are active on the puzzle.

**(2) Additive:** All `ACTIVE` (\*) spaces from the mask will activate corresponding spaces on the current puzzle, no matter the current puzzle state.

```pycon
>>> puzzle = WordSearch("dog cat pig", size=15)
>>> puzzle.apply_mask(Ellipse(15, 7))
>>> puzzle.show_mask()
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # * * * * * * * # # # #
# * * * * * * * * * * * * * #
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
# * * * * * * * * * * * * * #
# # # # * * * * * * * # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
>>> puzzle.apply_mask(Ellipse(7, 15, method=2))
>>> puzzle.show_mask()
# # # # # # * * * # # # # # #
# # # # # * * * * * # # # # #
# # # # # * * * * * # # # # #
# # # # # * * * * * # # # # #
# # # # * * * * * * * # # # #
# * * * * * * * * * * * * * #
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
# * * * * * * * * * * * * * #
# # # # * * * * * * * # # # #
# # # # # * * * * * # # # # #
# # # # # * * * * * # # # # #
# # # # # * * * * * # # # # #
# # # # # # * * * # # # # # #
```

Using the additive method (`method=2`) on the second vertical oval mask, you can see that it doesn't interact with the previous mask at all, it simply activates all of it's `ACTIVE` areas on the current puzzle.

**(3) Subtractive:** All `ACTIVE` (\*) spaces from the mask will deactivate corresponding spaces on the current puzzle, no matter the current puzzle state.

```pycon
>>> puzzle = WordSearch("dog cat pig", size=15)
>>> puzzle.apply_mask(Ellipse(15, 7))
>>> puzzle.show_mask()
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # * * * * * * * # # # #
# * * * * * * * * * * * * * #
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
* * * * * * * * * * * * * * *
# * * * * * * * * * * * * * #
# # # # * * * * * * * # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
>>> puzzle.apply_mask(Ellipse(7, 15, method=3))
>>> puzzle.show_mask()
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# * * * # # # # # # # * * * #
* * * * # # # # # # # * * * *
* * * * # # # # # # # * * * *
* * * * # # # # # # # * * * *
# * * * # # # # # # # * * * #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
# # # # # # # # # # # # # # #
```

By using the subtractive method (`method=3`) on the second vertical oval mask, you can see that it doesn't interact with the previous mask at all, it simply deactivates all of its `ACTIVE` areas on the current puzzle.

## Mask().static

A `Puzzle` object retains all applied masks so that they can be reapplied if the puzzle size changes. Only masks marked as non static `Mask.static = False` will be reapplied. All masks are marked as `static=True` by default so users don't experience unexpected results when using many of the methods available on the `WordSearch` object.

This property exists because there are many masks types that are calculated for you based on the puzzle size so these masks can easily scale if adjust the puzzle. The problem arises when you create custom/non-calculated masks that can't be easily recalculated to fit on a different puzzle size. In this case (`Mask.static = True`) the mask will remain in `Puzzle.masks` but will not be re-applied when the puzzle size changes.

If you would like to remove all static masks from a puzzle, you can use the `remove_static_masks()` method. If you want to remove all masks from a puzzle (static or not), use the `remove_masks()` method.

## Applying Masks To A Puzzle

Masks can be applied individually to a `WordSearch` puzzle object using `apply_mask()` like above, or you can apply multiple masks all at once use the `apply_masks()` method.

```pycon
>>> puzzle = WordSearch("dog cat pig", size=15)
>>> mask1 = (Ellipse(15, 7))
>>> mask2 = (Ellipse(7, 15, method=2))
>>> puzzle.apply_masks([mask1, mask2])
>>> puzzle.show_mask()
```

## Bitmap

Bitmap masks act just like their name implies. Each puzzle square can be masked by supplying a list of (x, y) coordinate points.

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import Bitmap
>>> puzzle = WordSearch("dog cat pig", size=5)
>>> puzzle.apply_mask(Bitmap(points=[(0, 0), (0, 4), (4, 0), (4, 4)], method=3))
>>> puzzle.show()
-----------
WORD SEARCH
-----------
  X D S
P T O J K
I E G T P
G R A M C
  C W G

Find these words: CAT, DOG, PIG
* Words can go E, NE, S, and, SE.

Answer Key: CAT NE @ (2, 5), DOG S @ (3, 1), PIG S @ (1, 2)
```

## Compound

Compound masks are made up of other masks and are used to create complex shapes for your puzzle.

Take for example a simple six-pointed star...

```python
class Star6(CompoundMask):
    def __init__(self) -> None:
        super().__init__()
        self.masks = [
            (RegularPolygon()),
            (RegularPolygon(angle=180, method=2)),
        ]
```

As you can see the six-pointed is made from two triangles. The first is upright and the second is rotated 180° and using the additive method (2).

How about a donut 🍩 (torus)...

```python
class Donut(CompoundMask):
    def __init__(self) -> None:
        super().__init__()

    def generate(self, puzzle_size: int) -> None:
        self.puzzle_size = puzzle_size
        self._mask = Mask.build_mask(puzzle_size, ACTIVE)
        donut, hole = Donut.calculate_golden_donut_ratio(self.puzzle_size)
        self.masks = [
            Ellipse(donut, donut),
            Ellipse(hole, hole, method=3),
        ]
        for mask in self.masks:
            mask.generate(self.puzzle_size)
            self._apply_mask(mask)

    @staticmethod
    def calculate_golden_donut_ratio(puzzle_size: int) -> Tuple[int, int]:
        donut = puzzle_size - 1 if puzzle_size % 2 == 0 else puzzle_size
        hole = int(math.pow(puzzle_size - 2, 2) // (3 * (puzzle_size - 1)))
        if hole % 2 == 0:
            hole += 1
        return donut, hole
```

The donut is created from two [ellipses](#ellipse), a larger outer and a smaller inner using the subtractive method (3).

ℹ️ You can see even more complex Compound masks in the source code for the built-in shapes.

## Ellipse

[Ellipse](https://en.wikipedia.org/wiki/Ellipse) masks can be generated at any size by providing `width` and `height`. Ellipse masks are drawn from their center point.

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import Ellipse
>>> p = WordSearch(size=21)
>>> p.random_words(25)
>>> m = Ellipse(height=11)
>>> p.apply_mask(m)
>>> p.show()
-----------------------------------------
               WORD SEARCH               
-----------------------------------------
            G M O M E N T G I            
      T P N A H H C I T I Z E N X P      
    F Q I Z G R N E B E A U T I F U L    
  R J L T I P O T M R K R E S E A R C H  
L F E D H L I M G I N A T U R E J N V D G
V E Q W E T H H B M C N D E S P I T E Q F
F L N H C A C M P U A L W R I T E R K L M
  V A E E A B T W M H Q E F C E L L F T  
    S Y E Z O A U Q Z D O C T O R Z S    
      T X L R H Y P O S I T I V E U      
            S B T C J B A N K            

Find these words: ARTICLE, BANK, BEAUTIFUL, CELL, CITIZEN, DESPITE, DOCTOR, FEELING, HELP, HER, HIGH, HUMAN, LOT, MOMENT, NATURE, POSITIVE, RESEARCH, SECTION, TEACH, WRITER, YEAH
* Words can go E, SE, NE, and, S.

Answer Key: ARTICLE SE @ (7, 2), BANK E @ (12, 11), BEAUTIFUL E @ (11, 3), CELL E @ (15, 8), CITIZEN E @ (10, 2), DESPITE E @ (13, 6), DOCTOR E @ (12, 9), FEELING NE @ (1, 7), HELP NE @ (4, 7), HER SE @ (9, 2), HIGH NE @ (5, 5), HUMAN NE @ (8, 10), LOT NE @ (6, 10), MOMENT E @ (8, 1), NATURE E @ (11, 5), POSITIVE E @ (10, 10), RESEARCH E @ (13, 4), SECTION NE @ (3, 9), TEACH NE @ (4, 10), WRITER E @ (13, 7), YEAH NE @ (4, 9)
```

## Image

An Image mask is a subclass of a [Bitmap mask](#bitmap) and is used for generating masks from raster images.

ℹ️ Ideally, the raster image should be a single color (dark) on a solid or transparent background (think black pixels on white background). Multi-color images will work, but know that all colors will be converted to grayscale first.

![201008880-00142ade-6845-4b71-80b2-90db793374a7](https://user-images.githubusercontent.com/44387852/209578082-2cf1c2ea-7fdb-4d64-8d6b-389ecf1db77e.jpg)

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import Image
>>> p = WordSearch(size=30)
>>> p.random_words(25)
>>> p.apply_mask(Image("/path/to/image/mask.jpg"))
>>> p.show()
-----------------------------------------------------------
                        WORD SEARCH
-----------------------------------------------------------
                            J N U R C D
                    B O D Y D T V E W B R A T G
                V W C V R G N X Z L S U O U Q N I F
              S E T A Y B E Q L P A Y D X P G C Y X
          Q L D W R P Q V L     Q T N G F L Q A O D T Q
      N H S F P G E K E         D I R E J A L K R U W B
    U B I H V     A G           E O D T U N S O V I R V F
  I S J M O I     T         E D V N       T P I P N M S D
  T N B S U M               O H E S       E W     J C A E
  Z F O E L Y             X U P L H V     V         I C W P
F V L T L D X         B R I T A O I A             C V C H N
K G O H F R U       F D J N S R P P U           E B I O O O
O J N X U             S Q T I T O T J         K P T L R L T
D M G O I             K I E D N A             G S Y U D E H
I K F Q               S A R E E Z             E B J V I R I
S A E J       E       C L E W R       Z       Y V L T N D N
C H C E A H J S N     W R S L A     A R A     S M Z Y G E G
O W O I P I V W O R R Y G T X B E C O M M E R C I A L W A
V N A U V T L A U T H O R I C O R S G P H O N E O W D G L
E S F S R S O U T H E R N N F U I M I N S T E A D X N S J
R I F Y M G T E Z L J Q K G X T F D S F S U F F E R P X O
V S E Q Z R M S U                       R E M E M B E R
H T C P O A P H                           P S H O T Q G
Y E T F N                                   U V K I N D
  R F K L         Z P E A C E Y R I N M     L A J A
  E M E J       J F E E L I N G P E A B R O T H E R
    G D W B A P P E A R C O S D H U P Z M K X F X
        R O A D R L Y S E Q P W L Q C A R R Y P
```

## Polygon

Polygon masks accept a list of points (>= 3) as (x, y) tuples. During mask generation those points will be connected (in order) using the [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm), then the shape will be filled using the `Polygon.fill_shape()` method.

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import Polygon
>>> p = WordSearch(size=11)
>>> p.random_words(15)
>>> p.apply_mask(Polygon([(1, 1), (7, 4), (2, 9)]))
>>> p.show()
-------------
 WORD SEARCH
-------------
S N
D E J K
V E P S A I
T D A I R Z J
  V P N E V
  O E G A
  I R J
  C Z
  E

Find these words: AREA, NEED, PAPER, SING, VOICE
* Words can go E, SE, NE, and, S.

Answer Key: AREA S @ (5, 3), NEED S @ (2, 1), PAPER S @ (3, 3), SING S @ (4, 3), VOICE S @ (2, 5)
```

## Rectangle

Rectangle masks are generated at a given width and height. Rectangle masks are drawn from their top-left. You can change the position of the rectangle by specifying an origin point during initialization.

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import Rectangle
>>> p = WordSearch(size=21)
>>> p.random_words(15)
>>> p.apply_mask(Rectangle(5, 21))
>>> p.show()
-----------
WORD SEARCH
-----------
 D S R C B
 O C E H Z
 C I D J B
 H E U M D
 A N C C A
 N C E E S
 G E Q L K
 E R A L Y
 I M U W R
 N C T D E
 D K H O S
 I U O W O
 V F R N U
 I T O I R
 D L H R C
 U A B F E
 A T N Y T
 L E F E W
 F R S L U
 L B A C K
 O K M N L

Find these words: ASK, AUTHOR, BACK, CELL, CHANGE, FOR, INDIVIDUAL, LATER, OWN, REDUCE, RESOURCE, SCIENCE
* Words can go E, SE, NE, and, S.

Answer Key: ASK S @ (5, 5), AUTHOR S @ (3, 8), BACK E @ (2, 20), CELL S @ (4, 5), CHANGE S @ (1, 3), FOR SE @ (2, 13), INDIVIDUAL S @ (1, 9), LATER S @ (2, 15), OWN S @ (4, 11), REDUCE S @ (3, 1), RESOURCE S @ (5, 9), SCIENCE S @ (2, 1)
```

## Regular Polygon

[Regular Polygon](https://en.wikipedia.org/wiki/Regular_polygon) masks are a subclass of the [Polygon](#polygon) mask and are calculated by providing a number of vertices. You can also specify the radius, center point (from which the vertices are calculated), and rotation angle.

```pycon
>>> from word_search_generator.mask import RegularPolygon
>>> p = WordSearch(size=21)
>>> p.random_words(15)
>>> p.apply_mask(RegularPolygon(3))
>>> p.show()
-------------------------------------
             WORD SEARCH
-------------------------------------
                  N
                J H Q
                P O B
              Z A T H P
              S U E R D
            U O E L E K H
          W X N S T T N I B
          O I J A N S T K G
        F G W V E X N O Y E O
        A O I M G O S G M B J
      M N R E T R D U E O E L G
    I S P V J F X O C W E X O R F
    X L O M Q I C A P X E M Z N D
  B A M P E R F O R M Q U A O X E V
  P E R I O D L G V O I C E R K D T
V X Q O G P S I M P L Y U V B W I F E

Find these words: FRONT, HOTEL, IMAGINE, MOVEMENT, NOW, PERFORM, PERIOD, PRIVATE, SEEM, SIMPLY, SOMEONE, VOICE, WEAR, WIFE
* Words can go E, SE, NE, and, S.

Answer Key: FRONT NE @ (8, 12), HOTEL S @ (10, 2), IMAGINE NE @ (3, 12), MOVEMENT NE @ (4, 14), NOW NE @ (5, 11), PERFORM E @ (5, 14), PERIOD E @ (2, 15), PRIVATE NE @ (5, 12), SEEM SE @ (11, 10), SIMPLY E @ (7, 16), SOMEONE SE @ (11, 8), VOICE E @ (10, 15), WEAR SE @ (12, 12), WIFE E @ (16, 16)
```