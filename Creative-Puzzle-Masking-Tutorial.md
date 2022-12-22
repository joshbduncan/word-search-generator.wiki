The built-in masking tools allow you to create some pretty fun WordSearch puzzles. Here are a few examples to give you an idea of what's possible.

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

## #hashtag Puzzle Mask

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
>>> p.apply_mask(m)
>>> p.show()
-------------------------------------------------
                   WORD SEARCH
-------------------------------------------------
          Z F J I F           K D I J S
          G A E V E           M F B E V
          W T N G E           T O I L H
          O H T O L           P X A N C
          M E E U I           C Y E X A
Y X J X Z U R R M N P X I P M Q U T D G L Y B J G
U H I N D E E D J G E M Y L B A B O R P K L N L V
C E B H T M E L B O R P Q S M P C J L M R W Y G E
F V S M W G C G U E N A X A C E R T A I N L Y H O
C T G T B O L N A G R E E S U C O F E T S J X M N
          P A I M H           S G I U O
          E I D A O           N C T L D
          K M U Z R           Q H U A A
          O D L Q X           K L C V Y
          P R C G F           F H E K E
O W J F X W G N R Q P O E Q C L A N V Q I H R Q M
L H L W D Z S I C E X T Y M K U M R E A R C X A U
D Y O C N R O O P U F Q R H R J Y K S J R O S R X
L V K A P U G Z S I C F X U O D T Q U L B T F T L
G F R Y F A F R W O X A O M T M I P G A H A Q K X
          Q T D Y K           H R A G R
          M E H W U           L U V E E
          J K S T L           L C G S N
          D H A K M           A E P T E
          Q Z D H E           B S J I G

Find these words: AGREE, BALL, CERTAINLY, CLAIM, ENTER, FAR, FATHER, FEELING, FINALLY, FOCUS, FOR, GENERAL, INCLUDING, INDEED, OFFER, OLD, POOR, PROBABLY, PROBLEM, SECURITY, SUGGEST, TODAY, TRAVEL, TRUTH, VALUE
* Words can go S, E, SE, SW, N, NE, W, and, NW.

Answer Key: AGREE E @ (9, 10), BALL N @ (16, 25), CERTAINLY E @ (15, 9), CLAIM S @ (7, 9), ENTER S @ (8, 2), FAR SE @ (16, 15), FATHER S @ (7, 1), FEELING S @ (10, 1), FINALLY SE @ (17, 2), FOCUS W @ (18, 10), FOR NW @ (23, 19), GENERAL N @ (20, 25), INCLUDING N @ (8, 17), INDEED E @ (3, 7), OFFER NW @ (13, 20), OLD S @ (1, 16), POOR W @ (9, 18), PROBABLY W @ (20, 7), PROBLEM W @ (12, 8), SECURITY N @ (17, 25), SUGGEST S @ (19, 18), TODAY S @ (20, 10), TRAVEL NW @ (22, 19), TRUTH SE @ (12, 17), VALUE N @ (19, 14)
```

## Smiley Face

```pycon
>>> puzzle_size = 21
>>> p = WordSearch(size=puzzle_size)
>>> p.random_words(25)
>>> m = CompoundMask()
>>> m.add_mask(Ellipse())
>>> m.add_mask(Rectangle(2, 6, origin=(6, 4), method=3))
>>> m.add_mask(Rectangle(2, 6, origin=(13, 4), method=3))
>>> m.add_mask(Rectangle(9, 2, origin=(6, 14), method=3))
>>> m.add_mask(Rectangle(2, 2, origin=(5, 13), method=3))
>>> m.add_mask(Rectangle(2, 2, origin=(14, 13), method=3))
>>> p.apply_mask(m)
>>> p.show()
-----------------------------------------
               WORD SEARCH
-----------------------------------------
              I U D A J L W
          H E A R C W V N J V E
        N M D I O M R U X W I L L
      E A O A N J E O C I U K V P G
    S F M F     L T P A Z     U J T M
  B L U Y F     S H G M S     Y H G O F
  W S G T I     O O T E I     U F X C E
U X L A D C     C D H R N     J N K L V P
J N F T E I     I L E A C     K E B M L R
K W S C D A     A T S K E     D I U A Z O
X Q A J O L G U L B E O C R I S A E C E V
V E U C Z N N O T H I N G S S E D I G X E
P X Q K O W U E M E F O N O R Q L A P Y H
T J W S P     V Z C L I P A     H E R D W
  R P R Y                       T O R F
  G X F U W                   I T A Q A
    A V A I L A B L E A W M P S E W G
      B R U X Q F X E R K S I F H I
        K I Z E M D A B E H T J D
          F J N I C E D U Y Z I
              B J P Y B N H

Find these words: AGE, AREA, AVAILABLE, CAMERA, DEAL, DESPITE, FEAR, HEAR, HISTORY, IDEA, INSIDE, METHOD, NOTHING, OFFICIAL, PEACE, POSSIBLE, PROVE, SINCE, SOCIAL, SONG, THESE, WILL
* Words can go S, E, SE, and, NE.

Answer Key: AGE NE @ (18, 13), AREA NE @ (14, 14), AVAILABLE E @ (3, 17), CAMERA S @ (12, 4), DEAL NE @ (17, 12), DESPITE NE @ (12, 20), FEAR NE @ (16, 18), HEAR E @ (6, 2), HISTORY NE @ (14, 19), IDEA NE @ (9, 20), INSIDE NE @ (12, 14), METHOD S @ (10, 3), NOTHING E @ (7, 12), OFFICIAL S @ (6, 4), PEACE NE @ (1, 13), POSSIBLE NE @ (13, 14), PROVE S @ (21, 8), SINCE S @ (13, 6), SOCIAL S @ (9, 6), SONG NE @ (4, 14), THESE S @ (11, 7), WILL E @ (14, 3)
```