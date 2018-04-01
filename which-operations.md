# which-operations

関数[#!expr]

<説明>

  形式 : which-operations  _object_

object に送ることのできるメッセージのリストを返す。

<例>

        (defclass a () ((aa 1)) () :gettable) -> a
        (defclass b () ((bb 1)) (a) :gettable) -> b
        (defmethod (a mult) () (!!* !aa 2)) -> mult
        (defmethod (b mult) () (!!* !bb 3)) -> mult
        (which-operations a) -> 
        	(belongs-to /= = \. \.. bas:send-if-handles 
        	 bas:eval-inside-yourself describe-operations 
        	 which-operations operation-handle-p get-handler-for 
        	 describe)
        [1 which-operations] -> 
        	(mod ** / * - + > >= <= < belong-to /= = \. \..
        	 bas:send-if-handles bas:eval-inside-yourself
        	 describe-operations which-operations
        	 operation-handlep-p get-handle-for describe)


# which-operations

メッセージ

<説明>

  メッセージとして使われた which-operations は、関数として使われた
which-operations と同じ。
