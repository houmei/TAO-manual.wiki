# with-input-from-string

関数[#!macro]

<説明>

  形式 : with-input-from-string _pair-list &rest form1 form2 ... formN_

pair-list は、(var string) という形式。
pair-list の var が、string の値から連続するキャラクタを与える文字入力ストリームに束縛されて、form1 form2 ... formN が実行され、formN の結果を返す。
このストリームは、自動的に with-input-from-stream 形式の出口でクローズされる。
この時、その出口が正常か異常かは問われない。