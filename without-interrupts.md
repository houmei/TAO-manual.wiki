# without-interrupts

関数[#!subr]

<説明>

  形式 : without-interrupts _&rest form1 form2 ... formN_

中断無しに、form1 form2 ... formN を実行する。
control-C や control-\ 等のような中断は無視される。