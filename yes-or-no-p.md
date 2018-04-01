# yes-or-no-p

関数[#!expr]

<説明>

  形式 : yes-or-no-p _&opt string &rest arg1 arg2 ... argN_

答えが yes (または Y) か no (または N) になるような質問をユーザーに尋ね、yes ならば t、no ならば nil となる。
yes, no 以外を入力すると、警告を表示してベルを鳴らす。
string は質問を表すフォーマット文字列で、arg1 arg2 ... argN はその引数。

<例>

        (yes-or-no-p "Are you ready?") -> {bell} Are you ready?
        yes -> t
        no -> nil
        (yes-or-no-p "Cannot connect to network host ~S. Retry?" 
        	host-name)
        -> {bell} Cannot connect to network host \"Ho\". Retry?
        yes -> t
        no -> nil
        yes,no 以外  " ...Please respond with yes or no" {bell} により
        再度 yes,no を要求してくる。
        {bell} はベルが鳴る。