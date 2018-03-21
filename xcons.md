# xcons

関数[#!subr]

<説明>

  形式 : xcons arg1 arg2

arg2 が car 部であり、arg1 が cdr 部であるコンスを作り、それを返す。

<例>

        x = '(a b c)  y = '(d e f) のとき
        (xcons x y) -> ((d e f) a b c)
        (xcons 'a 'b) -> (b . a)
