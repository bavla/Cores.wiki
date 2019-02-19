# Example: temporal PS cores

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
```