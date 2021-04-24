Welcome to the kou-ishizaki.github.io wiki!
# PCN ひろしま

<サンプルコード>

50 IF INKEY()=DOWN GOTO 90
51 IF Y=19 AND T=0 LC0,0:?"ボール":B=B+1:?B:WAIT100:GOTO 10
52 IF Y=19 AND T!=0 ?"ストライク":X=X+1:?X:WAIT50:IF X=3 END ELSE GOTO 10
60 Y=Y+1
70 WAIT 6
80 GOTO 20
90 IF Y=15 ?"ホームラン！":WAIT 50
92 IF Y=14 OR Y=16 ?"ヒット":WAIT50
93 IF Y<14 OR Y>16 ?"ストライク" :X=X+1:?X: WAIT50: IF X=3 END ELSE GOTO 10
94 Y=Y-1
95 CLS
96 LC 4,15:?"%"
97 LC 5,Y:?"%"
98 WAIT 1
99 IF Y=0 END
100 GOTO 94
