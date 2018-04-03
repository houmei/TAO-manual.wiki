# with-open-stream

関数[#!macro]

<説明>

  形式 : with-open-stream _pair-list &rest form1 form2 ... formN_

pair-list は (var stream) という形。pair-list の stream が評価され、ストリームが生成される。
pair-list の var はその値として生成されたストリームに束縛され、form1 form2 ... formN が実行され、formN の評価結果が、返される。
このストリームは、自動的に with-open-stream 形式の出口でクローズされ、その出口が正常か異常かは問われない。
