# with-open-file

関数[#!macro]

<説明>

  形式 : with-open-file _sfo &rest form1 form2 ... formN_

ファイルをオープンし、ファイルへのストリームを、変数とパス名のリストsfo にバインドし、form1 form2 ... formN を評価する。  
制御が本体を離れた時、正常であっても、異常であっても、ファイルは自動的に閉じられる。

<例>

        (with-open-file (ifile name :direction :input)
          (with-open-file (ofile (merge-pathname-defaults ifile nil 
        			"out")
                             :direction :output :if-exists :supersede)
        (transduce-file ifile ofile)))