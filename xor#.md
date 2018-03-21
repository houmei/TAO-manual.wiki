# xor#
ロカティブオペレータ

<説明>

  形式 : loc1 xor# loc2

2 つの引数のビット xor (exclusive or) 操作を行う。

<例>

        (signed-integer-locatives p q r) -> (p q r)
        (p <- #5252) -> 2730
        (q <- #7070) -> 3640
        (r <- (p xor# q )) -> 1170 (#2222)
