# within-package

関数[#!macro]

<説明>

  形式 : within-package _package form1 form2 ..._

package 内で、順にform1 form2 ... を評価し、最後の評価値を返す。

<例>

        (!gg (make-package "gonta")), then
        (within-package gg (car '(a b c))) -> a
