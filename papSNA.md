# Example: Social network analysis co-authors

http://vladowiki.fmf.uni-lj.si/doku.php?id=tq:work:cores:bib

https://github.com/bavla/SocNet/wiki/WAt

```
gdir = 'D:/vlado/work/Python/graph/Nets'
wdir = 'D:/vlado/work/Python/graph/JSON/tcores'
# ddir = 'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt'
ddir = 'D:/vlado/work/Python/WoS/SocNet/2018/Time/WAt'
# cdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N

net = ddir+"/WAcum.json"
WAtc = N.loadNetsJSON(net)
WAcN = WAtc.TQnormal()
# normalized collaboration
Ct = WAcN.TQtwo2oneCols()
# Newman collaboration
Ctt = WAtc.TQtwo2oneNorm(nType="Newman")
```

multiauthors
```
>>> net = ddir+"/WAins.json"; WAti = N.loadNetsJSON(net)
>>> A = list(WAti.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAti._nodes[a][3]['lab'],WAti.TQnetInSum(a)] for a in A ]
>>> M = [ [e[0],TQ.TqMax(e[1])] for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(M) if t[1] > 24 ]
>>> len(L)
48
>>> for i in L: print(i,M[i])

86 ['CHEN_L', 35]
214 ['LI_Y', 67]
433 ['KIM_S', 28]
770 ['WANG_J', 43]
773 ['CHEN_J', 29]
...
9844 ['YANG_Y', 29]
14208 ['ZHANG_X', 44]
23511 ['GUO_L', 26]
24610 ['MA_J', 38]
>>> 
```


```
t1 = datetime.now(); print("started: ",t1.ctime(),"\n")
CCore = cores.wdegTQcores(Ctt,1e-5,2)
t2 = datetime.now(); print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
MC = [ [e,TQ.TqMax(CCore[e])] for e in CCore ]
def takeSecond(elem): return elem[1]
MC.sort(key=takeSecond, reverse=True)
L = [ i for (i,t) in enumerate(M) if t[1] > 8 ]
for i in range(500): 
   k = MC[i][0]
   if not((k-1) in L):
      print(i,k,Ctt._nodes[k][3]['lab'],MC[i][1])

```


```
0 31 BORGATTI_S 24.83333333333331
1 5567 EVERETT_M 24.83333333333331
3 1475 FOWLER_J 17.361782661782655
156 2814 PATTISON_P 11.112026862026863
158 8984 OHARA_K 11.099999999999996
207 35813 LISBOA_E 10.0
208 35814 COUTINHO_C 10.0
225 1498 GRABOWSK_A 9.666666666666666
226 6388 KOSINSKI_R 9.666666666666666
236 2781 DAVEY-RO_M 9.322222222222221
237 24657 MEYBODI_M 9.166666666666666
238 24665 REZVANIA_A 9.166666666666666
275 1516 BATAGELJ_V 8.835106382978728
276 1911 DOREIAN_P 8.835106382978728
277 5568 FERLIGOJ_A 8.835106382978728
278 5582 MRVAR_A 8.835106382978728
283 2321 LITWIN_H 8.666666666666668
284 71495 STOECKEL_K 8.666666666666668
330 13323 AGUILLO_I 8.166666666666668
331 27877 ORTEGA_J 8.166666666666668
363 8709 ARENTZE_T 7.727777777777776
364 30661 TIMMERMA_H 7.727777777777776
369 8193 STEINHAU_H 7.666666666666667
370 8773 METZKE_C 7.666666666666667
376 7234 TOBIN_K 7.650000000000001
389 32983 BRODKA_P 7.433333333333325
401 49937 VASILAKO_A 7.361111111111102
416 3595 PATACCHI_E 7.333333333333329
429 1670 KRAUSE_J 7.1095238095238065
430 1707 CROFT_D 7.1095238095238065
431 1708 JAMES_R 7.1095238095238065
440 186 AGGARWAL_C 7.0318348318348285
443 26027 KANDHWAY_K 7.0
444 27658 THOVEX_C 7.0
445 29023 KURI_J 7.0
446 34832 TRICHET_F 7.0
448 52293 CHELMIS_C 6.966666666666667
449 33947 PRASANNA_V 6.966666666666665
466 17225 ABBASI_A 6.905494505494505
469 406 ALBERT_R 6.866666666666667
474 3787 KILLWORT_P 6.833333333333337
475 497 BERNARD_H 6.833333333333334
476 33484 STATTNER_E 6.833333333333334
477 33485 COLLARD_M 6.833333333333334
488 1019 LEYDESDO_L 6.666666666666671
489 1027 VANDENBE_P 6.666666666666671
491 5453 ALTMANN_J 6.666666666666666

```