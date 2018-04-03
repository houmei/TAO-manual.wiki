# with-output-to-string

関数[#!macro]

<説明>

  形式 : with-output-to-string _vs &rest form1 form2 ... formN_

vs を文字出力ストリームに束縛して、form1 form2 ... formN が実行される。
そのストリームへのすべての出力はストリングにセーブされる。
このストリームは、自動的に with-output-to-stream 形式の出口でクローズされる。
この時、その出口が正常か異常かは問われない。