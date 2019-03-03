# Example: temporal PS cores

  * [Standard normalization](#standard-normalization)
  * [Newman's normalization](#newman-normalization)
  * [Corrected PsCoresTQ](#Corrected-PsCoresTQ)


## Standard normalization

We computed the (standard) normalized co-authorship temporal network as described  [[here|https://github.com/bavla/Cores/wiki/NormBibTemp]]. On the obtained network `CcTest.json` we applied the temporal PS cores procedure:
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
# wdir = 'c:/users/batagelj/work/python/graph/JSON/SN5'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
import TQ
# fJSON = 'ConnectivityWeighted.json'
# fJSON = "violenceE.json"
# fJSON = 'stem.json'
# fJSON = 'CcCtest.json'
# fJSON = 'Terror news 50.json'
# fJSON = 'CcCSN5.json'
fJSON = 'CcTest.json'
# S = N.loadNetJSON(fJSON); G = S.pairs2edges()
G = N.loadNetJSON(fJSON)
# G.saveNetJSON(file="Terror50E",indent=1)
# fJSON = 'ConnectivityTest.json'
# fJSON = 'ExampleB.json'
# fJSON = 'PathfinderTest.json'
# G = N.Graph.loadNetJSON(fJSON)
G.delLoops()
print("Temporal Ps cores in: ",fJSON)
t1 = datetime.datetime.now()
print("started: ",t1.ctime(),"\n")
Tmin,Tmax = G._info['time']
D = { u: G.TQnetSum(u) for u in G._nodes }
# print("Sum =",D,"\n")
Core = { u: [d for d in D[u] if d[2]==0] for u in G.nodes() }
# core number = 0
D = { u: [d for d in D[u] if d[2]>0] for u in G.nodes() }
D = { u: d for u,d in D.items() if d!=[] }
Dmin = { u: min([e[2] for e in d]) for u,d in D.items() }
step = 0
while len(D)>0:
   step += 1
   dmin,u = min( (v,k) for k,v in Dmin.items() )
   if step % 100 == 1:
      print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
   cCore = TQ.TQ.complement(Core[u],Tmin,Tmax+1)
   core = TQ.TQ.extract(cCore,[d for d in D[u] if d[2] == dmin])
   if core!=[]:
      Core[u] = TQ.TQ.sum(Core[u],core)
      D[u] = TQ.TQ.cutGE(TQ.TQ.sum(D[u],TQ.TQ.minus(core)),dmin) 
      for link in G.star(u):
         v = G.twin(u,link)
         if not(v in D): continue
         chLink = TQ.TQ.minus(TQ.TQ.extract(core,G.getLink(link,'tq')))
         if chLink==[]: continue
         diff = TQ.TQ.cutGE(TQ.TQ.sum(D[v],chLink),0)  
         D[v] = [ (sd,fd,max(vd,dmin)) for sd,fd,vd in diff ]
         if len(D[v])==0: del D[v]; del Dmin[v]
         else: Dmin[v] = min([e[2] for e in D[v]])
   if len(D[u])==0: del D[u]; del Dmin[u]
   else: Dmin[u] = min([e[2] for e in D[u]])
print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
# print("\n-----\nCore =",Core)
t2 = datetime.datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
```

```
===== RESTART: C:\Users\batagelj\work\Python\graph\Nets\bib\PsCoresTQ.py =====
Temporal Ps cores in:  CcTest.json
started:  Tue Feb 19 14:49:57 2019 

  1. dmin=    0.0204   node= 548
101. dmin=    0.0238   node=5079
201. dmin=    0.0622   node=9917
301. dmin=    0.0764   node=4316
401. dmin=    0.0826   node=7756
501. dmin=    0.0900   node=7123
601. dmin=    0.0988   node= 873
701. dmin=    0.0988   node=6551
801. dmin=    0.0988   node=9833
901. dmin=    0.1094   node= 808
1001. dmin=    0.1094   node=5167
...
14201. dmin=    0.4950   node=9174
14301. dmin=    0.5000   node=1336
14401. dmin=    0.5000   node= 394
14501. dmin=    0.5100   node=1263
14601. dmin=    0.5694   node= 259
14701. dmin=    0.6147   node= 337
14801. dmin=    0.6786   node= 820
14901. dmin=    0.7500   node=2916
15001. dmin=    0.8611   node= 925
15101. dmin=    1.0604   node=1365
15201. dmin=    1.4653   node= 949
15275. dmin=    4.8958   node=3169

finished:  Tue Feb 19 14:50:16 2019 
time used:  0:00:18.591063
>>> Ca = TQ.TQ.TQdictCut(Core,1.5)
>>> for v in Ca:
   print("{0:3d} : {1:11s} ".format(v,G.getNode(v,'lab')),Ca[v])
```
The obtained results were manually rounded to three decimals and reordered according to the last value.
```
  20 : BORGATTI_S   [(1991, 1992, 1.583), (1992, 1993, 2.083), (1993, 1994, 2.583),
                     (1994, 1996, 3.083), (1996, 1997, 3.333), (1997, 1999, 3.583),
                     (1999, 2003, 4.333), (2003, 2005, 4.396), (2005, 2006, 4.646),
                     (2006, 2007, 4.896), (2007, 2009, 4.896)]
3169 : EVERETT_M    [(1991, 1992, 1.583), (1992, 1993, 2.083), (1993, 1994, 2.583),
                     (1994, 1996, 3.083), (1996, 1997, 3.333), (1997, 1999, 3.583),
                     (1999, 2003, 4.333), (2003, 2005, 4.396), (2005, 2006, 4.646),
                     (2006, 2007, 4.896), (2007, 2009, 4.896)]
 317 : BERNARD_H    [(1990, 1991, 1.512), (1991, 1995, 1.575), (1995, 1997, 1.655),
                     (1997, 1998, 1.695), (1998, 2001, 1.775), (2001, 2003, 1.815),
                     (2003, 2006, 1.843), (2006, 2007, 2.035), (2007, 2009, 2.035)]
2232 : KILLWORT_P   [(1990, 1991, 1.512), (1991, 1995, 1.575), (1995, 1997, 1.655),
                     (1997, 1998, 1.695), (1998, 2001, 1.775), (2001, 2003, 1.815),
                     (2003, 2006, 1.843), (2006, 2007, 2.035), (2007, 2009, 2.035)]
4551 : STEINHAU_H   [(2003, 2005, 1.500), (2005, 2006, 1.611), (2006, 2009, 1.833)]
4860 : METZKE_C     [(2003, 2005, 1.500), (2005, 2006, 1.611), (2006, 2009, 1.833)]
  75 : HOLLAND_P    [(1981, 1983, 1.500), (1983, 2009, 1.611)]
  78 : LEINHARD_S   [(1981, 1983, 1.500), (1983, 2009, 1.611)]
1673 : MCCARTY_C    [(2006, 2009, 1.738)]
1677 : JOHNSEN_E    [(2006, 2009, 1.738)]
3125 : SHELLEY_G    [(2006, 2009, 1.738)]
 925 : BONACICH_P   [(1997, 2009, 1.611)]
3840 : BIENENST_E   [(1997, 2009, 1.611)]
  69 : WASSERMA_S   [(2007, 2009, 1.509)]
1056 : FAUST_K      [(2007, 2009, 1.509)]
 949 : BATAGELJ_V   [(2007, 2009, 1.509)]
3170 : FERLIGOJ_A   [(2007, 2009, 1.509)]
1164 : DOREIAN_P    [(2007, 2009, 1.509)]
1166 : HUMMON_N     [(2007, 2009, 1.509)]
3225 : FARARO_T     [(2007, 2009, 1.509)]
1680 : PATTISON_P   [(2007, 2009, 1.509)]
2083 : ROBINS_G     [(2007, 2009, 1.509)]
2084 : SKVORETZ_J   [(2007, 2009, 1.509)]
  79 : NEWMAN_M     [(2005, 2007, 1.500)]
 796 : PARK_J       [(2005, 2007, 1.500)]
```


## Newman normalization

We first create the Newman's normalization of the co-authorship network from  WAcCum.json from SN5
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
ndir = 'c:/users/batagelj/work/python/graph/JSON/SN5'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
import TQ
file = ndir+'/WAcCum.json'
WA = N.loadNetJSON(file)
Cc = WA.TQtwo2oneNorm(nType='Newman')
fjson = 'CcNewman.json'
Cc.saveNetJSON(fjson,indent=2)
```
and apply PsCoresTQ on it
```
>>> 
===== RESTART: C:\Users\batagelj\work\Python\graph\Nets\bib\PsCoresTQ.py =====
Temporal Ps cores in:  CcNewman.json
started:  Wed Feb 20 12:18:36 2019 

  1. dmin=    0.0417   node= 548
101. dmin=    0.0488   node=5079
201. dmin=    0.1333   node=9918
301. dmin=    0.1667   node=4757
401. dmin=    0.1818   node=7854
501. dmin=    0.2000   node=7124
601. dmin=    0.2222   node= 880
701. dmin=    0.2222   node=6646
801. dmin=    0.2222   node=9835
901. dmin=    0.2500   node= 489
...
14701. dmin=    2.0000   node=10420
14801. dmin=    2.1667   node=  27
14901. dmin=    2.5000   node= 274
15001. dmin=    3.0000   node= 270
15101. dmin=    3.3333   node= 224
15201. dmin=    4.0000   node=4860
15301. dmin=    6.3333   node= 925
15331. dmin=   19.1667   node=3169

finished:  Wed Feb 20 12:18:55 2019 
time used:  0:00:19.157096
>>> C4 = TQ.TQ.TQdictCut(Core,4)
>>> len(C4)
47
>>> for v in C4:
   print("{0:3d} : {1:11s} ".format(v,G.getNode(v,'lab')),C4[v])
```
In the results we see the effects of rounding errors:
```
3170 : FERLIGOJ_A  [(1994, 1995, 4.0), (1995, 1999, 5.0), (1999, 2000, 4.999999999999999),
                    (2000, 2007, 5.0), (2007, 2009, 5.1000000000000005)]

1794 : COHEN_C     [(1981, 1987, 4.0), (1994, 1997, 4.0)]
```
In the Cohen's case the result should be  `[(1981, 2009,  4.000)]` - when in a cumulative network a node enters a PS-core at certain level it remains at at least this level.

**We have to correct our procedure to account for rounding errors**: the determined node's core value should be rounded to selected precision and temporal quantities standardized.

The results were manually "corrected"
```   
  20 : BORGATTI_S   [(1990, 1991,  5.000), (1991, 1992,  6.000), (1992, 1993,  8.000),
                     (1993, 1994, 10.000), (1994, 1996, 12.000), (1996, 1997, 13.000),
                     (1997, 1999, 14.000), (1999, 2003, 17.000), (2003, 2005, 18.000),
                     (2005, 2006, 18.167), (2006, 2009, 19.167)]
3169 : EVERETT_M    [(1990, 1991,  5.000), (1991, 1992,  6.000), (1993, 1994, 10.000),
                     (1994, 1996, 12.000), (1996, 1997, 13.000), (1999, 1998, 14.000),
                     (1999, 2003, 17.000), (2003, 2005, 17.167), (2005, 2006, 18.167),
                     (2006, 2009, 19.167)]
4551 : STEINHAU_H   [(2001, 2002,  4.000), (2002, 2003,  5.000), (2003, 2005,  6.000),
                     (2005, 2006,  6.333), (2006, 2009,  7.000)]
4860 : METZKE_C     [(2001, 2002,  4.000), (2002, 2003,  5.000), (2003, 2005,  6.000),
                     (2005, 2006,  6.333), (2006, 2009,  7.000)]
 317 : BERNARD_H    [(1982, 1987,  5.000), (1987, 1990,  5.333), (1990, 1991,  5.500),
                     (1991, 1995,  5.667), (1995, 1997,  5.867), (1997, 1998,  5.967),
                     (1998, 2001,  6.167), (2001, 2003,  6.267), (2003, 2006,  6.333),
                     (2006, 2009,  6.833)]
2232 : KILLWORT_P   [(1982, 1987,  5.000), (1987, 1990,  5.333), (1990, 1991,  5.500),
                     (1991, 1995,  5.667), (1995, 1997,  5.867), (1997, 1998,  5.967),
                     (1998, 2001,  6.167), (2001, 2003,  6.267), (2006, 2009,  6.833)]
  75 : HOLLAND_P    [(1973, 1981,  4.000), (1981, 1983,  6.000), (1983, 2009,  6.333)]
  78 : LEINHARD_S   [(1978, 1981,  4.000), (1981, 1983,  6.000), (1983, 2009,  6.333)]
 925 : BONACICH_P   [(1995, 1997,  4.333), (1997, 2009,  6.333)]
3840 : BIENENST_E   [(1995, 1997,  4.333), (1997, 2009,  6.333)]
  79 : NEWMAN_M     [(2005, 2009,  6.000)]
 796 : PARK_J       [(2005, 2009,  6.000)]
1789 : HANSSON_L    [(2007, 2009,  5.333)]
1792 : BJORKMAN_T   [(2007, 2009,  5.333)]
  69 : WASSERMA_S   [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                     (2007, 2009,  5.100)]
1056 : FAUST_K      [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                     (2007, 2009,  5.100)]
 949 : BATAGELJ_V   [(1994, 1995,  4.000), (1995, 2007,  5.000), (2007, 2009,  5.100)]
3170 : FERLIGOJ_A   [(1994, 1995,  4.000), (1995, 2007,  5.000), (2007, 2009,  5.100)]
1164 : DOREIAN_P    [(1995, 2007,  5.000), (2007, 2009,  5.100)]
1166 : HUMMON_N     [(1995, 2007,  5.000), (2007, 2009,  5.100)]
3225 : FARARO_T     [(1995, 2007,  5.000), (2007, 2009,  5.100)]
2084 : SKVORETZ_J   [(2004, 2006,  4.333), (2006, 2007,  4.833), (2007, 2009,  5.100)]
1680 : PATTISON_P   [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                     (2007, 2009,  5.100)]
2083 : ROBINS_G     [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                     (2007, 2009,  5.100)]
3618 : KOSINSKI_R   [(2006, 2009,  5.000)]
 936 : GRABOWSK_A   [(2006, 2009,  5.000)]
2622 : CHOU_K       [(2001, 2005,  4.000), (2005, 2009,  5.000)]
3026 : CHI_I        [(2001, 2005,  4.000), (2005, 2009,  5.000)]
2248 : MASUDA_N     [(2006, 2009,  4.833)]
5240 : KONNO_N      [(2006, 2009,  4.833)]
3174 : MRVAR_A      [(2002, 2009,  4.667)]
 133 : BARABASI_A   [(2002, 2009,  4.333)]
 258 : ALBERT_R     [(2002, 2009,  4.333)]
 224 : SUITOR_J     [(2000, 2009,  4.333)]
1673 : MCCARTY_C    [(2006, 2009,  4.333)]
1677 : JOHNSEN_E    [(2006, 2009,  4.333)]
2307 : PILLEMER_K   [(2000, 2009,  4.333)]
3125 : SHELLEY_G    [(2006, 2009,  4.333)]
 241 : WELLMAN_B    [(2001, 2009,  4.167)]
1124 : HAMPTON_K    [(2001, 2009,  4.167)]
1336 : ENNETT_S     [(1996, 2006,  4.000), (2006, 2007,  4.048), (2007, 2009,  4.148)]
1365 : BAUMAN_K     [(1996, 2006,  4.000), (2006, 2007,  4.048), (2007, 2009,  4.148)]
 401 : HAWKINS_J    [(1987, 2009,  4.000)]
 428 : FRASER_M     [(1987, 2009,  4.000)]
1794 : COHEN_C      [(1981, 2009,  4.000)]
3693 : SOKOLOVS_J   [(1981, 2009,  4.000)]
12232 : LEINHARD_   [(1973, 2009,  4.000)]
```
## Corrected PsCoresTQ

To account for rounding errors we added a function `rounD(x,d)` and rounded the sum of TQs in computing `Core`. We use this function also to round the final results before printing to 3 decimal places. 

`PsCoresTQr.py`
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
import TQ
def rounD(n, decimals=0):
   multiplier = 10 ** decimals
   return round(n * multiplier) / multiplier
fJSON = 'CcNewman.json'
G = N.loadNetJSON(fJSON)
G.delLoops()
print("Temporal Ps cores in: ",fJSON)
t1 = datetime.datetime.now()
print("started: ",t1.ctime(),"\n")
Tmin,Tmax = G._info['time']
D = { u: G.TQnetSum(u) for u in G._nodes }
# print("Sum =",D,"\n")
Core = { u: [d for d in D[u] if d[2]==0] for u in G.nodes() }
# core number = 0
D = { u: [d for d in D[u] if d[2]>0] for u in G.nodes() }
D = { u: d for u,d in D.items() if d!=[] }
Dmin = { u: min([e[2] for e in d]) for u,d in D.items() }
step = 0
while len(D)>0:
   step += 1
   dmin,u = min( (v,k) for k,v in Dmin.items() )
   if step % 100 == 1:
      print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
   cCore = TQ.TQ.complement(Core[u],Tmin,Tmax+1)
#   core = TQ.TQ.extract(cCore,[d for d in D[u] if d[2] == dmin])
   core = TQ.TQ.extract(cCore,[d for d in D[u] if d[2] <= dmin])
   if core!=[]:
#      Core[u] = TQ.TQ.sum(Core[u],core)
      Core[u] = [ (s,f,rounD(v,7)) for (s,f,v) in TQ.TQ.sum(Core[u],core) ]
      D[u] = TQ.TQ.cutGE(TQ.TQ.sum(D[u],TQ.TQ.minus(core)),dmin) 
      for link in G.star(u):
         v = G.twin(u,link)
         if not(v in D): continue
         chLink = TQ.TQ.minus(TQ.TQ.extract(core,G.getLink(link,'tq')))
         if chLink==[]: continue
         diff = TQ.TQ.cutGE(TQ.TQ.sum(D[v],chLink),0)  
         D[v] = [ (sd,fd,max(vd,dmin)) for sd,fd,vd in diff ]
         if len(D[v])==0: del D[v]; del Dmin[v]
         else: Dmin[v] = min([e[2] for e in D[v]])
   if len(D[u])==0: del D[u]; del Dmin[u]
   else: Dmin[u] = min([e[2] for e in D[u]])
print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
# print("\n-----\nCore =",Core)
t2 = datetime.datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
```

```
==== RESTART: C:/Users/batagelj/work/Python/graph/Nets/bib/PsCoresTQr.py ====
Temporal Ps cores in:  CcNewman.json
started:  Wed Feb 20 18:19:41 2019 

  1. dmin=    0.0417   node= 548
101. dmin=    0.0488   node=5079
201. dmin=    0.1333   node=9918
301. dmin=    0.1667   node=4757
401. dmin=    0.1818   node=7854
501. dmin=    0.2000   node=7124
601. dmin=    0.2222   node= 880
...
14601. dmin=    2.0000   node=3857
14701. dmin=    2.0000   node=10420
14801. dmin=    2.1667   node=  27
14901. dmin=    2.5000   node= 274
15001. dmin=    3.0000   node= 270
15101. dmin=    3.3333   node= 224
15201. dmin=    4.0000   node=4860
15301. dmin=    6.3333   node= 925
15331. dmin=   19.1667   node=3169

finished:  Wed Feb 20 18:20:01 2019 
time used:  0:00:19.415111
>>> C4 = TQ.TQ.TQdictCut(Core,4)
>>> CR = { k : TQ.TQ.standard([ (s,f,rounD(v,3)) for (s,f,v) in C4[k] ]) for k in C4 }
>>> for v in CR:
   print("{0:3d} : {1:11s} ".format(v,G.getNode(v,'lab')),CR[v])
```

```  
   20 : BORGATTI_S   [(1990, 1991,  5.000), (1991, 1992,  6.000), (1992, 1993,  8.000),
                      (1993, 1994, 10.000), (1994, 1996, 12.000), (1996, 1997, 13.000),
                      (1997, 1999, 14.000), (1999, 2003, 17.000), (2003, 2005, 17.167),
                      (2005, 2006, 18.167), (2006, 2009, 19.167)]
 3169 : EVERETT_M    [(1990, 1991,  5.000), (1991, 1992,  6.000), (1993, 1994, 10.000),
                      (1994, 1996, 12.000), (1996, 1997, 13.000), (1997, 1999, 14.000),
                      (1999, 2003, 17.000), (2003, 2005, 17.167), (2005, 2006, 18.167),
                      (2006, 2009, 19.167)]
 4551 : STEINHAU_H   [(2001, 2002,  4.000), (2002, 2003,  5.000), (2003, 2005,  6.000),
                      (2005, 2006,  6.333), (2006, 2009,  7.000)]
 4860 : METZKE_C     [(2001, 2002,  4.000), (2002, 2003,  5.000), (2003, 2005,  6.000),
                      (2005, 2006,  6.333), (2006, 2009,  7.000)]
  317 : BERNARD_H    [(1982, 1987,  5.000), (1987, 1990,  5.333), (1990, 1991,  5.500),
                      (1991, 1995,  5.667), (1995, 1997,  5.867), (1997, 1998,  5.967),
                      (1998, 2001,  6.167), (2001, 2003,  6.267), (2003, 2006,  6.333),
                      (2006, 2009,  6.833)]
 2232 : KILLWORT_P   [(1982, 1987,  5.000), (1987, 1990,  5.333), (1990, 1991,  5.500),
                      (1991, 1995,  5.667), (1995, 1997,  5.867), (1997, 1998,  5.967),
                      (1998, 2001,  6.167), (2001, 2003,  6.267), (2006, 2009,  6.833)]
   75 : HOLLAND_P    [(1973, 1981,  4.000), (1981, 1983,  6.000), (1983, 2009,  6.333)]
   78 : LEINHARD_S   [(1978, 1981,  4.000), (1981, 1983,  6.000), (1983, 2009,  6.333)]
  925 : BONACICH_P   [(1995, 1997,  4.333), (1997, 2009,  6.333)]
 3840 : BIENENST_E   [(1995, 1997,  4.333), (1997, 2009,  6.333)]
   79 : NEWMAN_M     [(2004, 2005,  4.000), (2005, 2009,  6.000)]
  796 : PARK_J       [(2004, 2005,  4.000), (2005, 2007,  6.000)]
 1789 : HANSSON_L    [(2007, 2009,  5.333)]
 1792 : BJORKMAN_T   [(2007, 2009,  5.333)]
   69 : WASSERMA_S   [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                      (2007, 2009,  5.100)]
 1056 : FAUST_K      [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                      (2007, 2009,  5.100)]
  949 : BATAGELJ_V   [(1994, 1995,  4.000), (1995, 2007,  5.000), (2007, 2009,  5.100)]
 3170 : FERLIGOJ_A   [(1994, 1995,  4.000), (1995, 2007,  5.000), (2007, 2009,  5.100)]
 1164 : DOREIAN_P    [(1995, 2007,  5.000), (2007, 2009,  5.100)]
 1166 : HUMMON_N     [(1995, 2007,  5.000), (2007, 2009,  5.100)]
 3225 : FARARO_T     [(1995, 2007,  5.000), (2007, 2009,  5.100)]
 1680 : PATTISON_P   [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                      (2007, 2009,  5.100)]
 2083 : ROBINS_G     [(2004, 2005,  4.000), (2005, 2006,  4.333), (2006, 2007,  4.833),
                      (2007, 2009,  5.100)]
 2084 : SKVORETZ_J   [(1996, 2004,  4.000), (2004, 2006,  4.333), (2006, 2007,  4.833), 
                      (2007, 2009,  5.100)]
  936 : GRABOWSK_A   [(2006, 2009,  5.000)]
 3618 : KOSINSKI_R   [(2006, 2009,  5.000)]
 2622 : CHOU_K       [(2001, 2005,  4.000), (2005, 2009,  5.000)]
 3026 : CHI_I        [(2001, 2005,  4.000), (2005, 2009,  5.000)]
 2248 : MASUDA_N     [(2006, 2009,  4.833)]
 5240 : KONNO_N      [(2006, 2009,  4.833)]
 3174 : MRVAR_A      [(2002, 2009,  4.667)]
  133 : BARABASI_A   [(2002, 2009,  4.333)]
  224 : SUITOR_J     [(2000, 2009,  4.333)]
  258 : ALBERT_R     [(2002, 2009,  4.333)]
 1673 : MCCARTY_C    [(2006, 2009,  4.333)]
 1677 : JOHNSEN_E    [(2006, 2009,  4.333)]
 2307 : PILLEMER_K   [(2000, 2009,  4.333)]
 3125 : SHELLEY_G    [(2006, 2009,  4.333)]
  241 : WELLMAN_B    [(2001, 2009,  4.167)]
 1124 : HAMPTON_K    [(2001, 2009,  4.167)]
 1336 : ENNETT_S     [(1996, 2006,  4.000), (2006, 2007,  4.048), (2007, 2009,  4.148)]
 1365 : BAUMAN_K     [(1996, 2006,  4.000), (2006, 2007,  4.048), (2007, 2009,  4.148)]
  401 : HAWKINS_J    [(1987, 2009,  4.000)]
  428 : FRASER_M     [(1987, 2009,  4.000)]
 1794 : COHEN_C      [(1981, 2009,  4.000)]
 3693 : SOKOLOVS_J   [(1981, 2009,  4.000)]
12232 : LEINHARD_    [(1973, 2009,  4.000)]
```

Note that the entries `12232 : LEINHARD_` and `78 : LEINHARD_S` belong to the same author (synonyms). We can join them into
```
   78 : LEINHARD_S   [(1973, 1981,  4.000), (1981, 1983,  6.000), (1983, 2009,  6.333)]
```
The correction produces better results, but there are still some bugs possible - for example in `3169 : EVERETT_M` the term `(1992, 1993,  8.000)` is missing. Similarly in `2232 : KILLWORT_P` the term `(2003, 2006,  6.333)` is missing. Also in `796 : PARK_J` the end year should be 2009.

## Another correction

March 3, 2019

```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
import TQ
eps = 1e-5
def rounD(n, decimals=0):
   multiplier = 10 ** decimals
   return round(n * multiplier) / multiplier
fJSON = 'CcNewman.json'
G = N.loadNetsJSON(fJSON)
G.delLoops()
print("Temporal Ps cores in: ",fJSON)
t1 = datetime.datetime.now()
print("started: ",t1.ctime(),"\n")
Tmin,Tmax = G._info['time']
D = { u: G.TQnetSum(u) for u in G._nodes }
# print("Sum =",D,"\n")
Core = { u: [d for d in D[u] if d[2]==0] for u in G.nodes() }
# core number = 0
D = { u: [d for d in D[u] if d[2]>0] for u in G.nodes() }
D = { u: d for u,d in D.items() if d!=[] }
Dmin = { u: min([e[2] for e in d]) for u,d in D.items() }
step = 0
while len(D)>0:
   step += 1
   dmin,u = min( (v,k) for k,v in Dmin.items() )
   if step % 100 == 1:
      print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
   cCore = TQ.TQ.complement(Core[u],Tmin,Tmax+1)
   core = TQ.TQ.extract(cCore,[d for d in D[u] if d[2] <= dmin+eps])
   if core!=[]:
      Core[u] = TQ.TQ.sum(Core[u],core)
      D[u] = TQ.TQ.cutGE(TQ.TQ.sum(D[u],TQ.TQ.minus(core)),dmin) 
      for link in G.star(u):
         v = G.twin(u,link)
         if not(v in D): continue
         chLink = TQ.TQ.minus(TQ.TQ.extract(core,G.getLink(link,'tq')))
         if chLink==[]: continue
         diff = TQ.TQ.cutGE(TQ.TQ.sum(D[v],chLink),0-eps)  
         D[v] = [ (sd,fd,max(vd,dmin)) for sd,fd,vd in diff ]
         if len(D[v])==0: del D[v]; del Dmin[v]
         else: Dmin[v] = min([e[2] for e in D[v]])
   if len(D[u])==0: del D[u]; del Dmin[u]
   else: Dmin[u] = min([e[2] for e in D[u]])
print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
# print("\n-----\nCore =",Core)
t2 = datetime.datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
C4 = TQ.TQ.TQdictCut(Core,4-eps)
CR = { k : TQ.TQ.standard([ (s,f,rounD(v,3)) for (s,f,v) in C4[k] ]) for k in C4 }
for v in CR:
   print("{0:5d} : {1:11s} ".format(v,G.getNode(v,'lab')),CR[v]) 
```

```
==== RESTART: C:\Users\batagelj\work\Python\graph\Nets\bib\PsCoresTQt.py ====
Temporal Ps cores in:  CcNewman.json
started:  Sun Mar  3 21:56:58 2019 

  1. dmin=    0.0417   node= 548
101. dmin=    0.0488   node=5079
201. dmin=    0.1333   node=9918
...
14601. dmin=    3.5000   node=  69
14701. dmin=    5.3333   node=2232
14751. dmin=   19.1667   node=3169

finished:  Sun Mar  3 21:57:16 2019 
time used:  0:00:18.233043
   20 : BORGATTI_S   [(1990, 1991, 5.0), (1991, 1992, 6.0), (1992, 1993, 8.0), (1993, 1994, 10.0), (1994, 1996, 12.0), (1996, 1997, 13.0), (1997, 1999, 14.0), (1999, 2003, 17.0), (2003, 2005, 17.167), (2005, 2006, 18.167), (2006, 2009, 19.167)]
   69 : WASSERMA_S   [(2004, 2005, 4.0), (2005, 2006, 4.333), (2006, 2007, 4.833), (2007, 2009, 5.1)]
   75 : HOLLAND_P    [(1973, 1981, 4.0), (1981, 1983, 6.0), (1983, 2009, 6.333)]
   78 : LEINHARD_S   [(1978, 1981, 4.0), (1981, 1983, 6.0), (1983, 2009, 6.333)]
   79 : NEWMAN_M     [(2004, 2005, 4.0), (2005, 2009, 6.0)]
  133 : BARABASI_A   [(2002, 2009, 4.333)]
  224 : SUITOR_J     [(2000, 2009, 4.333)]
  241 : WELLMAN_B    [(2001, 2009, 4.167)]
  258 : ALBERT_R     [(2002, 2009, 4.333)]
  317 : BERNARD_H    [(1982, 1987, 5.0), (1987, 1990, 5.333), (1990, 1991, 5.5), (1991, 1995, 5.667), (1995, 1997, 5.867), (1997, 1998, 5.967), (1998, 2001, 6.167), (2001, 2003, 6.267), (2003, 2006, 6.333), (2006, 2009, 6.833)]
  401 : HAWKINS_J    [(1987, 2009, 4.0)]
  428 : FRASER_M     [(1987, 2009, 4.0)]
  796 : PARK_J       [(2004, 2005, 4.0), (2005, 2009, 6.0)]
  925 : BONACICH_P   [(1995, 1997, 4.333), (1997, 2009, 6.333)]
  936 : GRABOWSK_A   [(2006, 2009, 5.0)]
  949 : BATAGELJ_V   [(1994, 1995, 4.0), (1995, 2007, 5.0), (2007, 2009, 5.1)]
 1056 : FAUST_K      [(2004, 2005, 4.0), (2005, 2006, 4.333), (2006, 2007, 4.833), (2007, 2009, 5.1)]
 1124 : HAMPTON_K    [(2001, 2009, 4.167)]
 1164 : DOREIAN_P    [(1995, 2007, 5.0), (2007, 2009, 5.1)]
 1166 : HUMMON_N     [(1995, 2007, 5.0), (2007, 2009, 5.1)]
 1336 : ENNETT_S     [(1996, 2006, 4.0), (2006, 2007, 4.048), (2007, 2009, 4.148)]
 1365 : BAUMAN_K     [(1996, 2006, 4.0), (2006, 2007, 4.048), (2007, 2009, 4.148)]
 1673 : MCCARTY_C    [(2006, 2009, 4.333)]
 1677 : JOHNSEN_E    [(2006, 2009, 4.333)]
 1680 : PATTISON_P   [(2004, 2005, 4.0), (2005, 2006, 4.333), (2006, 2007, 4.833), (2007, 2009, 5.1)]
 1789 : HANSSON_L    [(2007, 2009, 5.333)]
 1792 : BJORKMAN_T   [(2007, 2009, 5.333)]
 1794 : COHEN_C      [(1981, 2009, 4.0)]
 2083 : ROBINS_G     [(2004, 2005, 4.0), (2005, 2006, 4.333), (2006, 2007, 4.833), (2007, 2009, 5.1)]
 2084 : SKVORETZ_J   [(1996, 2004, 4.0), (2004, 2006, 4.333), (2006, 2007, 4.833), (2007, 2009, 5.1)]
 2232 : KILLWORT_P   [(1982, 1987, 5.0), (1987, 1990, 5.333), (1990, 1991, 5.5), (1991, 1995, 5.667), (1995, 1997, 5.867), (1997, 1998, 5.967), (1998, 2001, 6.167), (2001, 2003, 6.267), (2003, 2006, 6.333), (2006, 2009, 6.833)]
 2248 : MASUDA_N     [(2006, 2009, 4.833)]
 2307 : PILLEMER_K   [(2000, 2009, 4.333)]
 2622 : CHOU_K       [(2001, 2005, 4.0), (2005, 2009, 5.0)]
 3026 : CHI_I        [(2001, 2005, 4.0), (2005, 2009, 5.0)]
 3125 : SHELLEY_G    [(2006, 2009, 4.333)]
 3169 : EVERETT_M    [(1990, 1991, 5.0), (1991, 1992, 6.0), (1992, 1993, 8.0), (1993, 1994, 10.0), (1994, 1996, 12.0), (1996, 1997, 13.0), (1997, 1999, 14.0), (1999, 2003, 17.0), (2003, 2005, 17.167), (2005, 2006, 18.167), (2006, 2009, 19.167)]
 3170 : FERLIGOJ_A   [(1994, 1995, 4.0), (1995, 2007, 5.0), (2007, 2009, 5.1)]
 3174 : MRVAR_A      [(2002, 2009, 4.667)]
 3225 : FARARO_T     [(1995, 2007, 5.0), (2007, 2009, 5.1)]
 3618 : KOSINSKI_R   [(2006, 2009, 5.0)]
 3693 : SOKOLOVS_J   [(1981, 2009, 4.0)]
 3840 : BIENENST_E   [(1995, 1997, 4.333), (1997, 2009, 6.333)]
 4551 : STEINHAU_H   [(2001, 2002, 4.0), (2002, 2003, 5.0), (2003, 2005, 6.0), (2005, 2006, 6.333), (2006, 2009, 7.0)]
 4860 : METZKE_C     [(2001, 2002, 4.0), (2002, 2003, 5.0), (2003, 2005, 6.0), (2005, 2006, 6.333), (2006, 2009, 7.0)]
 5240 : KONNO_N      [(2006, 2009, 4.833)]
12232 : LEINHARD_    [(1973, 2009, 4.0)]
>>> 
```

