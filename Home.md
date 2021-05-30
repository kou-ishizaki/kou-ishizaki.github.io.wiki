Welcome to the kou-ishizaki.github.io wiki!
# PCN ひろしま

<サンプルコード>

1 O=0
2 X=0
3 B=0
4 IF O=3 END
10 T=RND(3)
11 Y=0
20 CLS
21 ?T:LC 21,0:?"ｽﾄﾗｲｸ";x;"ﾎﾞｰﾙ";B;"ｱｳﾄ";O
30 LC 4,15:?"%"
40 LC 5,Y:?"0"
50 IF INKEY()=DOWN GOTO 90
51 IF Y=19 AND T=0 LC0,0:?"ﾎﾞｰﾙ":B=B+1:?B:WAIT100:GOTO 10
52 IF Y=19 AND T!=0 ?"ｽﾄﾗｲｸ":X=X+1:?X:WAIT50:IF X=3 O=O+1:GOTO 2 ELSE GOTO 10
60 Y=Y+1
70 WAIT 6
80 GOTO 20
90 IF T=0 AND Y<24 ?"ｽﾄﾗｲｸ" :X=X+1:?X: WAIT50: IF X=3 O=O+1 :GOTO 2 ELSE GOTO 10
91 IF Y=15 ?"ﾎｰﾑﾗﾝ!":WAIT 50
92 IF Y=14 OR Y=16 ?"ﾋｯﾄ":WAIT50
93 IF Y<14 OR Y>16 ?"ｽﾄﾗｲｸ" :X=X+1:?X: WAIT50: IF X=3 O=O+1 :GOTO 2 ELSE GOTO 10
94 Y=Y-1
95 CLS
96 LC 4,15:?"%"
97 LC 5,Y:?"0"
98 WAIT 1
99 IF Y=0 END
100 GOTO 94