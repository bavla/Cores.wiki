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
def rounD(n, decimals=0):
   multiplier = 10 ** decimals
   return round(n * multiplier) / multiplier
t1 = datetime.now(); print("started: ",t1.ctime(),"\n")
CCore = cores.wdegTQcores(Ctt,1e-5,2)
t2 = datetime.now(); print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
MC = [ [e,TQ.TqMax(CCore[e])] for e in CCore ]
def takeSecond(elem): return elem[1]
MC.sort(key=takeSecond, reverse=True)
L = [ i for (i,t) in enumerate(M) if t[1] > 8 ]
for i in range(600): 
   k = MC[i][0]
   if not((k-1) in L):
      print("{0:3d} : {1:6d} {2:10s} {3:6.3f}".format(i+1,
         k,Ctt._nodes[k][3]['lab'],rounD(MC[i][1],3)))
```


```
  1 :     31 BORGATTI_S 24.833
  2 :   5567 EVERETT_M  24.833
  4 :   1475 FOWLER_J   17.362
 64 :  18078 ZHAO_H     12.993
 80 :  11729 LIN_W      12.778
 94 :  23740 ZHENG_H    12.445
113 :  29162 TANG_X     12.036
132 :   7163 SUN_C      11.598
...
593 :  23649 NEAL_Z      6.156
594 :  24673 CAPPELLA_E  6.156
595 :  24677 NEAL_J      6.156
596 :  28304 LIM_E       6.156
597 :  28788 XIE_W       6.156
598 :   3299 SONG_M      6.143
599 :  27417 YUAN_P      6.143
600 :   3809 GUO_Q       6.127
>>>
```
> 6.5

```
>>> Sel = [
 'BORGATTI_S', 'EVERETT_M', 'FOWLER_J', 'PATTISON_P', 'OHARA_K', 'LISBOA_E',
 'COUTINHO_C', 'GRABOWSK_A', 'KOSINSKI_R', 'DAVEY-RO_M', 'MEYBODI_M', 'REZVANIA_A',
 'BATAGELJ_V', 'DOREIAN_P', 'FERLIGOJ_A', 'MRVAR_A', 'LITWIN_H', 'STOECKEL_K',
 'AGUILLO_I', 'ORTEGA_J', 'ARENTZE_T', 'TIMMERMA_H', 'STEINHAU_H', 'METZKE_C',
 'TOBIN_K', 'BRODKA_P', 'VASILAKO_A', 'PATACCHI_E', 'KRAUSE_J', 'CROFT_D', 
 'JAMES_R', 'AGGARWAL_C', 'KANDHWAY_K', 'THOVEX_C', 'KURI_J', 'TRICHET_F',
 'CHELMIS_C', 'PRASANNA_V', 'ABBASI_A', 'ALBERT_R', 'KILLWORT_P', 'BERNARD_H',
 'STATTNER_E', 'COLLARD_M', 'LEYDESDO_L', 'VANDENBE_P', 'ALTMANN_J',
 'BLACHNIO_A', 'CRANMER_S', 'DESMARAI_B', 'FAUST_K', 'WASSERMA_S', 
 'SKVORETZ_J', 'FARARO_T', 'GIANNAKI_G']
>>> SA = [
 'LATKIN C', 'VALENTE T', 'DUNBAR R', 'NEWMAN M', 'CHRISTAK N', 'DOREIAN P', 
 'CARLEY K', 'BURT R', 'BORGATTI S', 'SNIJDERS T', 'BARABASI A', 'FOWLER J', 
 'KAZIENKO P', 'ROBINS G', 'WELLMAN B', 'FALOUTSO C', 'RAHMAN M', 'PATTISON P', 
 'JOHNSON J', 'MARTINEZ M', 'GONZALEZ M', 'RODRIGUE J', 'SCHNEIDE J', 'LEYDESDO L',
 'LITWIN H', 'RICE E', 'BONACICH P', 'RODRIGUE M', 'NGUYEN H', 'CROFT D', 
 'EVERETT M', 'MORRIS M', 'CONTRACT N', 'WHITE H', 'SKVORETZ J', 'PENTLAND A',
 'MOODY J', 'SMITH A', 'MARSDEN P', 'BERKMAN L', 'SMITH M', 'KRACKHAR D',
 'JACKSON M', 'THELWALL M', 'FRIEDKIN N', 'SINGH A', 'WASSERMA S', 'BRANDES U',
 'GONZALEZ A', 'KLEINBER J', 'FARINE D', 'BATAGELJ V', 'BREIGER R', 'WILLIAMS A',
 'SCOTT J', 'MASUDA N', 'FREEMAN L', 'WATTS D', 'LAZEGA E', 'FAUST K']
>>> Idx = Ctt.Index()
>>> SA = [ a.replace(" ","_") for a in SA ]
>>> SR = [ a for a in SA if not(a in Sel) ]
>>> for (i,a) in enumerate(SR):
   print("{0:3d} : {1:11s} {2:.3f}".format(i+1,a,CCore[Idx[a]][-1][2]))
  1 : LATKIN_C    9.322
  2 : VALENTE_T   8.311
  3 : DUNBAR_R    5.562
  4 : NEWMAN_M    7.333
  5 : CHRISTAK_N  17.362
  6 : CARLEY_K    5.867
  7 : BURT_R      3.000
  8 : SNIJDERS_T  5.353
  9 : BARABASI_A  11.000
 10 : KAZIENKO_P  7.433
 11 : ROBINS_G    11.112
 12 : WELLMAN_B   6.167
 ...
>>> SF = [
 'BORGATTI_S', 'EVERETT_M', 'FOWLER_J', 'CHRISTAK_N', 'PATTISON_P', 'ROBINS_G',
 'OHARA_K', 'BARABASI_A', 'LISBOA_E', 'COUTINHO_C', 'GRABOWSK_A', 'KOSINSKI_R',
 'LATKIN_C', 'DAVEY-RO_M', 'MEYBODI_M', 'REZVANIA_A', 'BATAGELJ_V', 'DOREIAN_P',
 'FERLIGOJ_A', 'MRVAR_A', 'LITWIN_H', 'STOECKEL_K', 'VALENTE_T', 'AGUILLO_I',
 'ORTEGA_J', 'ARENTZE_T', 'TIMMERMA_H', 'STEINHAU_H', 'METZKE_C', 'TOBIN_K',
 'BRODKA_P', 'KAZIENKO_P', 'NGUYEN_H', 'VASILAKO_A', 'NEWMAN_M', 'PATACCHI_E',
 'KRAUSE_J', 'CROFT_D', 'JAMES_R', 'AGGARWAL_C', 'KANDHWAY_K', 'THOVEX_C',
 'KURI_J', 'TRICHET_F', 'CHELMIS_C', 'PRASANNA_V', 'ABBASI_A', 'ALBERT_R', 
 'KILLWORT_P', 'BERNARD_H', 'STATTNER_E', 'COLLARD_M', 'LEYDESDO_L', 
 'VANDENBE_P', 'ALTMANN_J', 'BLACHNIO_A', 'CRANMER_S', 'DESMARAI_B', 'FAUST_K',
 'WASSERMA_S', 'SKVORETZ_J', 'FARARO_T', 'GIANNAKI_G' ]
>>> for (i,a) in enumerate(SF):
   print("{0:3d} : {1:11s} {2:.3f}".format(i+1,a,CCore[Idx[a]][-1][2]))
```

```
  1 : BORGATTI_S  24.833
  2 : EVERETT_M   24.833
  3 : FOWLER_J    17.362
  4 : CHRISTAK_N  17.362
  5 : PATTISON_P  11.112
  6 : ROBINS_G    11.112
  7 : OHARA_K     11.100
  8 : BARABASI_A  11.000
  9 : LISBOA_E    10.000
 10 : COUTINHO_C  10.000
 11 : GRABOWSK_A  9.667
 12 : KOSINSKI_R  9.667
 13 : LATKIN_C    9.322
 14 : DAVEY-RO_M  9.322
 15 : MEYBODI_M   9.167
 16 : REZVANIA_A  9.167
 17 : BATAGELJ_V  8.835
 18 : DOREIAN_P   8.835
 19 : FERLIGOJ_A  8.835
 20 : MRVAR_A     8.835
 21 : LITWIN_H    8.667
 22 : STOECKEL_K  8.667
 23 : VALENTE_T   8.311
 24 : AGUILLO_I   8.167
 25 : ORTEGA_J    8.167
 26 : ARENTZE_T   7.728
 27 : TIMMERMA_H  7.728
 28 : STEINHAU_H  7.667
 29 : METZKE_C    7.667
 30 : TOBIN_K     7.650
 31 : BRODKA_P    7.433
 32 : KAZIENKO_P  7.433
 33 : NGUYEN_H    7.423
 34 : VASILAKO_A  7.361
 35 : NEWMAN_M    7.333
 36 : PATACCHI_E  7.333
 37 : KRAUSE_J    7.110
 38 : CROFT_D     7.110
 39 : JAMES_R     7.110
 40 : AGGARWAL_C  7.032
 41 : KANDHWAY_K  7.000
 42 : THOVEX_C    7.000
 43 : KURI_J      7.000
 44 : TRICHET_F   7.000
 45 : CHELMIS_C   6.967
 46 : PRASANNA_V  6.967
 47 : ABBASI_A    6.905
 48 : ALBERT_R    6.867
 49 : KILLWORT_P  6.833
 50 : BERNARD_H   6.833
 51 : STATTNER_E  6.833
 52 : COLLARD_M   6.833
 53 : LEYDESDO_L  6.667
 54 : VANDENBE_P  6.667
 55 : ALTMANN_J   6.667
 56 : BLACHNIO_A  6.647
 57 : CRANMER_S   6.567
 58 : DESMARAI_B  6.567
 59 : FAUST_K     6.504
 60 : WASSERMA_S  6.504
 61 : SKVORETZ_J  6.504
 62 : FARARO_T    6.504
 63 : GIANNAKI_G  6.500
```
```
>>> res = { "program": "TQcoresPsT", "date": datetime.now().ctime() }
>>> res["network"] = Ctt._info["network"]
>>> res["time"] = Ctt._info["time"]
>>> res["Tlabs"] = Ctt._info["legends"]["Tlabs"]
>>> res["core"] = { u: (Ctt._nodes[u][3]['lab'],CCore[u]) for u in CCore }
>>> js = open("SocNet/SNAllPscore.json","w"); js.write(json.dumps(res)); js.close()
```

https://github.com/bavla/Cores/wiki/papSNAvis

