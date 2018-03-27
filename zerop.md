# zerop
関数[#!subr]

<説明>

形式 : zerop _number_

number が 0 ならば 0 を返し、それ以外なら nil を返す。  
引数が数値でなければならないことを除けば、(= x 0) と同じ。

<例>

        (zerop 1) -> nil
        (zerop 0) -> 0
        (zerop -2) -> nil
        (zerop nil) エラー
        (zerop "0") エラー
