# y-or-n-p

関数[#!expr]

<説明>

  形式 : y-or-n-p _&opt string &rest arg1 arg2 ... argN_

答えが yes (または Y) か no (または N) になるような質問をユーザーに尋ねる。
yes なら t、no なら nil となる。
string は質問を表すフォーマット文字列で、arg1 arg2 ... argN はその引数。

<例>

        (y-or-n-p "Are you ready?") -> Are you ready?
        yes -> t
        no -> nil
        (y-or-n-p "Cannot connect to network host ~S. Retry?" 
        	host-name)
        -> Cannot connect to network host \"Ho\". Retry?
        yes -> t
        no -> nil
        yes,no 以外  " ...Please respond with yes or no" により
        再度 yes,no を要求してくる。