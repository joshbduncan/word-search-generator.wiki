The built-in masking tools allow you to create some pretty fun WordSearch puzzles. Here are a few examples to give you an idea of what's possible.

## Smiley Face

```pycon
>>> from word_search_generator import WordSearch
>>> from word_search_generator.mask import CompoundMask, Ellipse, Rectangle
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

## Checkerboard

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

## #hashtag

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

## "Hole-y" Cross

```pycon
>>> puzzle_size = 21
>>> p = WordSearch(size=puzzle_size)
>>> p.random_words(25)
>>> m = CompoundMask()
>>> m.add_mask(Rectangle(7, 7, method=3))
>>> m.add_mask(Rectangle(7, 7, origin=(14, 0), method=3))
>>> m.add_mask(Rectangle(7, 7, origin=(0, 14), method=3))
>>> m.add_mask(Rectangle(7, 7, origin=(14, 14), method=3))
>>> m.add_mask(Ellipse(5, 5, method=3))
>>> p.apply_mask(m)
>>> p.show()
-----------------------------------------
               WORD SEARCH
-----------------------------------------
              J Q H T X W K
              G Z Y I B E S
              R W E D C X M
              E T H N I U A
              E O E Y B K L
              N D T L E M L
              I I R V X Y E
E R B H M Z V L A O J C B H N I Y V F H O
N D K W L E A F B       E E L T U G E I W
O B O T H E R A           R F N I V W G P
U R N O R E V W           C T O M O R U L
G I T M T G M J           P L A R U N Y A
H N R F A V I G W       Y O O Y I E V Z Y
I A A X F U T U R E M G O S T W X N K O S
              M H E I F U I
              U U A S X R T
              S M T S C S I
              I A Y I R E V
              C N V O A L E
              L J P N E F J
              Q G U R U B H

Find these words: ABOVE, AFTER, ARM, BEFORE, BOTH, CERTAIN, EAT, ENOUGH, EVIDENCE, FAR, FEW, FUTURE, GREEN, GUY, HUMAN, INTO, LOT, MENTION, MISSION, MUSIC, PLAY, POSITIVE, REALITY, SMALL, YOURSELF
* Words can go NE, E, S, and, SE.

Answer Key: ABOVE NE @ (8, 10), AFTER NE @ (3, 14), ARM NE @ (2, 14), BEFORE SE @ (13, 8), BOTH E @ (2, 10), CERTAIN SE @ (12, 8), EAT S @ (10, 15), ENOUGH S @ (1, 8), EVIDENCE NE @ (6, 9), FAR NE @ (8, 9), FEW S @ (19, 8), FUTURE E @ (5, 14), GREEN S @ (8, 2), GUY S @ (20, 10), HUMAN S @ (9, 15), INTO NE @ (1, 14), LOT S @ (15, 12), MENTION SE @ (13, 6), MISSION S @ (11, 14), MUSIC S @ (8, 15), PLAY S @ (21, 10), POSITIVE S @ (14, 12), REALITY NE @ (5, 11), SMALL S @ (14, 2), YOURSELF S @ (13, 13)
```

## Inverted Cross In Circle

```pycon
>>> puzzle_size = 21
>>> p = WordSearch(size=puzzle_size)
>>> p.random_words(25)
>>> m = CompoundMask()
>>> m.add_mask(Ellipse())
>>> m.add_mask(Rectangle(31, 3, origin=(0, 9), method=3))
>>> m.add_mask(Rectangle(3, 31, origin=(9, 0), method=3))
>>> p.apply_mask(m)
>>> p.show()
-----------------------------------------
               WORD SEARCH
-----------------------------------------
              N R       V I
          E T O E       B A C X
        Y A D V P       Y P S P H
      T E E H C R       U P U A F W
    D B B R G F E       M R D T K E X
  K S H A K E M S       E O K T F I K G
  Q I F T N S J E       D A N E A G F S
J E D S O U T H N       I C M R I H Q Z C
D Z G B L O O D T       A H A N L T X G O



A S X J R X E J G       N A T I O N A L P
K T O S M Q V P R       S T A N D A R D R
  I N E G J I I O       O V E F F E C T
  P T R O Y D E U       R E A L L Y N O
    Q V A C E C P       C M O N E O M
      E L T N E H       Q T Q V S D
        P G C I M       K H A E Y
          D E D R       W E Q S
              T P       L I

Find these words: APPROACH, BEAT, BED, BLOOD, EFFECT, EVIDENCE, FAIL, GOAL, GROUP, LEAVE, MEDIA, NATIONAL, PATTERN, PIECE, REALLY, REPRESENT, SERVE, SHAKE, SON, SOUTH, STANDARD, WEIGHT
* Words can go NE, E, SE, and, S.

Answer Key: APPROACH S @ (14, 2), BEAT NE @ (4, 5), BED NE @ (5, 5), BLOOD E @ (4, 9), EFFECT E @ (15, 15), EVIDENCE S @ (7, 13), FAIL S @ (17, 6), GOAL S @ (5, 15), GROUP S @ (9, 13), LEAVE NE @ (13, 21), MEDIA S @ (13, 5), NATIONAL E @ (13, 13), PATTERN S @ (16, 3), PIECE S @ (8, 14), REALLY E @ (13, 16), REPRESENT S @ (9, 1), SERVE S @ (4, 14), SHAKE E @ (3, 6), SON NE @ (17, 18), SOUTH E @ (4, 8), STANDARD E @ (13, 14), WEIGHT S @ (18, 4)
```