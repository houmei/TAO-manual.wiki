# when
関数[#!macro]

<説明>

  形式 : when _pred &rest body_

pred を評価し、nil の場合は nil を返し、nil 以外の場合は、body を左から
右に逐次評価し、最後の評価結果を返す。

    (when p a b c) = (and p (progn a b c))
                   = (cond (p a b c))
                   = (if p (progn a b c) nil)
                   = (unless (not p) a b c)
