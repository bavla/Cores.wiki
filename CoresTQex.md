# Example: Temporal cores

```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
# wdir = 'c:/users/batagelj/work/python/graph/JSON'
# wdir = 'c:/users/batagelj/work/python/graph/JSON/terror'
ndir = 'c:/users/batagelj/work/python/graph/JSON/test'
wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
import sys, os, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
import TQ
prLevel = 2
fJSON = ndir+'/ExampleA.json'
# fJSON = "Terror.json"
# fJSON = 'stem.json'
# fJSON = 'Terror news 50.json'
# S = N.loadNetJSON(fJSON); G = S.pairs2edges()
# fJSON = 'ConnectivityTest.json'
# fJSON = 'ExampleB.json'
# fJSON = 'PathfinderTest.json'
G = N.loadNetJSON(fJSON)
G.delLoops()
print("Temporal cores in: ",fJSON)
t1 = datetime.datetime.now()
print("started: ",t1.ctime(),"\n")
D = { u: G.TQnetDeg(u) for u in G._nodes }
if prLevel<2: print("Deg =",D,"\n")
Core = { u: [d for d in D[u] if d[2]==0] for u in G.nodes() }
# core number = 0
D = { u: [d for d in D[u] if d[2]>0] for u in G.nodes() }
D = { u: d for u,d in D.items() if d!=[] }
Dmin = { u: min([e[2] for e in d]) for u,d in D.items() }
step = 0
while len(D)>0:
   step += 1
   dmin,u = min( (v,k) for k,v in Dmin.items() )
   if (step % 500 == 1) or (prLevel < 2):
      print("{0:3d}. dmin={1:3d}   node={2:4d}".format(step,dmin,u))
   core = [ d for d in D[u] if d[2] == dmin ]
   Core[u] = TQ.TQ.sum(Core[u],core)
   change = TQ.TQ.setConst(core,-1)
   D[u] = TQ.TQ.cutGE(TQ.TQ.sum(D[u],change),dmin)
   if len(D[u])==0: del D[u]; del Dmin[u]
   else: Dmin[u] = min([e[2] for e in D[u]])
   for link in G.star(u):
      v = G.twin(u,link)
      if not(v in D): continue
      chLink = TQ.TQ.extract(G.getLink(link,'tq'),change)
      if chLink==[]: continue
      diff = TQ.TQ.cutGE(TQ.TQ.sum(D[v],chLink),0)
      if len(diff)==0: del D[v]; del Dmin[v]
      else:
         D[v] = TQ.TQ.standard([(sd,fd,max(vd,dmin)) for sd,fd,vd in diff])
         Dmin[v] = min([e[2] for e in D[v]])
print("{0:3d}. dmin={1:3d}   node={2:4d}".format(step,dmin,u))
if prLevel<2: print("\n-----\nCore =",Core)
t2 = datetime.datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
```

## ExampleC.json


[[https://github.com/bavla/Cores/blob/master/tCores/test/Example.png|alt=Example]]

Most of the links have value [ [1,10,1] ], except\
tq(6,9) = [ [2,8,1] ]; tq(2,11) = [ [3,5,1] ]; tq(14,16) = [ [4,6,1] ] .

```
>>> 
====== RESTART: C:\Users\batagelj\work\Python\graph\Nets\bib\CoresTQ.py ======
Temporal cores in:  c:/users/batagelj/work/python/graph/JSON/test/ExampleC.json
started:  Wed Feb 20 04:12:52 2019 

  1. dmin=  1   node=   1
 27. dmin=  3   node=  11

finished:  Wed Feb 20 04:12:52 2019 
time used:  0:00:00.039002
>>> Core
{1: [(1, 10, 1)],
 2: [(1, 10, 3)],
 3: [(1, 10, 3)],
 4: [(1, 10, 3)],
 5: [(1, 10, 3)],
 6: [(1, 3, 2), (3, 5, 3), (5, 10, 2)],
 7: [(1, 3, 2), (3, 5, 3), (5, 10, 2)],
 8: [(1, 3, 2), (3, 5, 3), (5, 10, 2)],
 9: [(1, 2, 1), (2, 8, 2), (8, 10, 1)], 
10: [(1, 2, 1), (2, 8, 2), (8, 10, 1)], 
11: [(1, 3, 2), (3, 5, 3), (5, 10, 2)], 
12: [(1, 10, 1)], 
13: [(1, 10, 1)], 
14: [(1, 4, 1), (4, 6, 2), (6, 10, 1)], 
15: [(1, 10, 1)], 
16: [(1, 10, 2)], 
17: [(1, 10, 2)], 
18: [(1, 10, 2)], 
19: [(1, 10, 1)]}
>>> C3 = TQ.TQ.TQdictCut(Core,3)
>>> C3
{2: [(1, 10, 3)], 
 3: [(1, 10, 3)],
 4: [(1, 10, 3)],
 5: [(1, 10, 3)],
 6: [(3, 5, 3)],
 7: [(3, 5, 3)],
 8: [(3, 5, 3)],
11: [(3, 5, 3)]}
>>> 
```