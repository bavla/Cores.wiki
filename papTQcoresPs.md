# Temporal Ps cores

```
def wdegTQcores(G,eps,prLevel=2):
   Tmin,Tmax = G._info['time']
   D = { u: G.TQnetSum(u) for u in G._nodes }
   for u in G._nodes:
      if D[u] == []: D[u] = [G._info['time'] + (0,)]
   if prLevel<2: print("Wdeg =",D,"\n")
   Core = { u: TQ.cutLE(D[u],0) for u in G.nodes() }
   # core number = 0
   D = { u: TQ.cutGT(D[u],0) for u in G.nodes() }
   D = { u: d for u,d in D.items() if d!=[] }
   Dmin = { u: TQ.minval(D[u]) for u in D }
   step = 0; oldmin = -1
   while len(D)>0:
      step += 1
      dmin,u = min( (v,k) for k,v in Dmin.items() )
      if (oldmin < dmin) or (prLevel < 2):
         print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
         oldmin = dmin
      cCore = TQ.complement(Core[u],Tmin,Tmax+1)
      core = TQ.extract(cCore,TQ.cutLE(D[u],dmin+eps))
      if core!=[]:
         Core[u] = TQ.sum(Core[u],core)
         D[u] = TQ.cutGE(TQ.sum(D[u],TQ.minus(core)),dmin) 
         for link in G.star(u):
            v = G.twin(u,link)
            if not(v in D): continue
            chLink = TQ.minus(TQ.extract(core,G.getLink(link,'tq')))
            if chLink==[]: continue
            diff = TQ.cutGE(TQ.sum(D[v],chLink),0-eps)  
            D[v] = TQ.lower(diff,dmin)
            if len(D[v])==0: del D[v]; del Dmin[v]
            else: Dmin[v] = TQ.minval(D[v])
      if len(D[u])==0: del D[u]; del Dmin[u]
      else: Dmin[u] = TQ.minval(D[u])
   print("{0:3d}. dmin={1:10.4f}   node={2:4d}".format(step,dmin,u))
   if prLevel<2: print("\n-----\nCore =",Core)
   return(Core)
```


```
#gdir = 'c:/users/batagelj/work/python/graph/Nets'
#wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
gdir = 'D:/vlado/work/Python/graph/Nets'
wdir = 'D:/vlado/work/Python/graph/JSON/tcores'
import sys, os, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
from TQ import *
from datetime import datetime
import cores

# eps = 1e-5
eps = 0
# dec = 3
dec = 0
# prLevel = 2 # basic reports
prLevel = 1 # detailed reports

def rounD(n, decimals=0):
   multiplier = 10 ** decimals
   return round(n * multiplier) / multiplier

fJSON = "./json/ConnectivityWeighted.json"

G = N.loadNetsJSON(fJSON)
G.delLoops()
print("Temporal Ps cores in: ",fJSON)
t1 = datetime.now()
print("started: ",t1.ctime(),"\n")
Core = cores.wdegTQcores(G,eps,prLevel)
t2 = datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
for v in Core:
   print("{0:5d} : {1:11s} ".format(v,G.getNode(v,'lab')),Core[v])
```


```
========= RESTART: D:/vlado/work/Python/graph/JSON/tcores/TQcoresPsT.py ========
Temporal Ps cores in:  ./json/ConnectivityWeighted.json
started:  Mon Aug 16 04:13:04 2021 

Wdeg = {
  1: [[1, 5, 3], [5, 9, 5]],
  2: [(1, 3, 7), (3, 9, 10)],
  3: [[1, 5, 4], [5, 9, 2]],
  4: [(1, 3, 4), (3, 9, 7)],
  5: [(1, 5, 10), (5, 9, 7)],
  6: [(1, 9, 7)],
  7: [(1, 5, 13), (5, 7, 10), (7, 9, 14)],
  8: [(1, 5, 13), (5, 9, 10)],
  9: [(1, 5, 19), (5, 9, 16)],
 10: [(1, 9, 11)],
 11: [(1, 7, 11), (7, 9, 15)],
 12: [(1, 9, 0)],
 13: [(2, 5, 6), (5, 8, 9)],
 14: [(2, 8, 7)],
 15: [(2, 5, 5), (5, 8, 8)]} 

  1. dmin=    2.0000   node=   3
  2. dmin=    3.0000   node=   1
  3. dmin=    4.0000   node=   2
  4. dmin=    4.0000   node=   3
  5. dmin=    4.0000   node=   2
  6. dmin=    4.0000   node=   4
  7. dmin=    5.0000   node=   1
  8. dmin=    5.0000   node=   2
  9. dmin=    5.0000   node=   4
 10. dmin=    5.0000   node=   5
 11. dmin=    5.0000   node=   6
 12. dmin=    5.0000   node=   5
 13. dmin=    5.0000   node=  15
 14. dmin=    5.0000   node=  13
 15. dmin=    5.0000   node=  14
 16. dmin=    7.0000   node=  14
 17. dmin=    7.0000   node=  13
 18. dmin=    7.0000   node=  15
 19. dmin=   10.0000   node=   7
 20. dmin=   10.0000   node=   8
 21. dmin=   10.0000   node=   9
 22. dmin=   10.0000   node=  10
 23. dmin=   10.0000   node=   8
 24. dmin=   10.0000   node=   9
 25. dmin=   10.0000   node=  11
 26. dmin=   10.0000   node=   7
 27. dmin=   10.0000   node=   9
 27. dmin=   10.0000   node=   9

-----
Core = {
  1: [(1, 5, 3), (5, 9, 5)],
  2: [(1, 5, 4), (5, 9, 5)],
  3: [(1, 5, 4), (5, 9, 2)],
  4: [(1, 5, 4), (5, 9, 5)],
  5: [(1, 9, 5)],
  6: [(1, 9, 5)],
  7: [(1, 9, 10)],
  8: [(1, 9, 10)],
  9: [(1, 9, 10)],
 10: [(1, 9, 10)],
 11: [(1, 9, 10)],
 12: [(1, 9, 0)],
 13: [(2, 5, 5), (5, 8, 7)],
 14: [(2, 5, 5), (5, 8, 7)],
 15: [(2, 5, 5), (5, 8, 7)]}

finished:  Mon Aug 16 04:13:05 2021 
time used:  0:00:00.244194
    1 : 1            [(1, 5, 3), (5, 9, 5)]
    2 : 2            [(1, 5, 4), (5, 9, 5)]
    3 : 3            [(1, 5, 4), (5, 9, 2)]
    4 : 4            [(1, 5, 4), (5, 9, 5)]
    5 : 5            [(1, 9, 5)]
    6 : 6            [(1, 9, 5)]
    7 : 7            [(1, 9, 10)]
    8 : 8            [(1, 9, 10)]
    9 : 9            [(1, 9, 10)]
   10 : 10           [(1, 9, 10)]
   11 : 11           [(1, 9, 10)]
   12 : 12           [(1, 9, 0)]
   13 : 13           [(2, 5, 5), (5, 8, 7)]
   14 : 14           [(2, 5, 5), (5, 8, 7)]
   15 : 15           [(2, 5, 5), (5, 8, 7)]
>>> 
```


```
# C4 = TQ.TQdictCut(Core,4-eps)
# CR = { k : TQ.standard([ (s,f,rounD(v,dec)) for (s,f,v) in C4[k] ]) for k in C4 }
# for v in CR:
#    print("{0:5d} : {1:11s} ".format(v,G.getNode(v,'lab')),CR[v])

```
