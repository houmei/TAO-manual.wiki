# warn
関数[#!expr]

<説明>

  形式 : warn format-string _&rest args_

エラーメッセージを出力し、nil を返す。
普通はデバッガにはいかない。  
(*break-on-warnings* によって制御される)。