# Example: Terror news

```
gdir = 'D:/vlado/work/Python/graph/Nets'
ndir = 'D:/vlado/work/Python/graph/JSON/tcores/json'
wdir = 'D:/vlado/work/Python/graph/JSON/tcores'
import sys, os, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
from TQ import *
from datetime import datetime
import cores

prLevel = 2 # basic reports
# prLevel = 1 # detailed reports

fJSON = ndir+"/Terror.json"

G = N.loadNetsJSON(fJSON); G.delLoops(); G.Info()
print("Temporal cores in: ",fJSON)
t1 = datetime.now()
print("started: ",t1.ctime(),"\n")
Core = cores.TQcores(G,prLevel)
t2 = datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)

res = { "program": "TQcores", "date": datetime.now().ctime() }
res["network"] = G._info["network"]
res["time"] = G._info["time"]
res["Tlabs"] = G._info["legends"]["Tlabs"]
res["core"] = { u: (G._nodes[u][3]['lab'],Core[u]) for u in Core } 
js = open("TerAllcore.json","w"); js.write(json.dumps(res)); js.close()
```

```
========== RESTART: D:/vlado/work/Python/graph/JSON/tcores/TQterror.py =========

network:  Terror 
 Terror news 
simple= False  directed= False  org= 1  mode= 1  multirel= False  temporal= True 
nodes= 13332  links= 243447  arcs= 0  edges= 243447
Tmin= 1  Tmax= 67
Temporal cores in:  D:/vlado/work/Python/graph/JSON/tcores/json/Terror.json
started:  Wed Aug 11 03:08:24 2021 

  1. dmin=  1   node=  15
501. dmin=  1   node=2110
...
5001. dmin=  1   node=6652
5501. dmin=  2   node= 800
...
17001. dmin=  2   node=13095
17501. dmin=  3   node= 674
...
24501. dmin=  3   node= 537
25001. dmin=  4   node= 132
...
30501. dmin=  4   node=7913
31001. dmin=  5   node= 287
...
35501. dmin=  5   node=4772
36001. dmin=  6   node=3359
...
39001. dmin=  6   node=7833
39501. dmin=  7   node=2008
40001. dmin=  7   node=10108
40501. dmin=  7   node=12754
41001. dmin=  8   node=9104
41501. dmin=  9   node=6477
42001. dmin= 10   node=3093
42501. dmin= 12   node=11266
42756. dmin= 17   node=12502

finished:  Wed Aug 11 03:09:53 2021 
time used:  0:01:29.064795
>>> res = { "program": "TQcores", "date": datetime.now().ctime() }
>>> res["network"] = G._info["network"]
>>> res["time"] = G._info["time"]
>>> res["Tlabs"] = G._info["legends"]["Tlabs"]
>>> res["core"] = { u: (G._nodes[u][3]['lab'],Core[u]) for u in Core }
>>> js = open("TerAllcore.json","w"); js.write(json.dumps(res)); js.close()
1247258
>>> Cut6 = { u: TQ.cutGE(Core[u],6) for u in Core }
>>> len(Cut6)
13332
>>> Cut6 = { u: d for u,d in Cut6.items() if d!=[] }
>>> len(Cut6)
2282
>>> res["core"] = { u: (G._nodes[u][3]['lab'],Cut6[u]) for u in Cut6 }
>>> js = open("Ter6core.json","w"); js.write(json.dumps(res)); js.close()
153080 
>>> CutX = { u: TQ.cutGE(Cut6[u],10) for u in Cut6 }
>>> len(CutX)
2282
>>> CutX = { u: d for u,d in CutX.items() if d!=[] }
>>> len(CutX)
494
>>> res["core"] = { u: (G._nodes[u][3]['lab'],CutX[u]) for u in CutX }
>>> js = open("Ter10core.json","w"); js.write(json.dumps(res)); js.close()
22148
>>> CutY = { u: TQ.cutGE(CutX[u],12) for u in CutX }
>>> len(CutY)
494
>>> CutY = { u: d for u,d in CutY.items() if d!=[] }
>>> len(CutY)
243
>>> res["core"] = { u: (G._nodes[u][3]['lab'],CutY[u]) for u in CutY }
>>> js = open("Ter12core.json","w"); js.write(json.dumps(res)); js.close()
10686
>>> CutZ = { u: TQ.cutGE(CutY[u],15) for u in CutY }
>>> len(CutZ)
243
>>> CutZ = { u: d for u,d in CutZ.items() if d!=[] }
>>> len(CutZ)
34
>>> res["core"] = { u: (G._nodes[u][3]['lab'],CutZ[u]) for u in CutZ }
>>> js = open("Ter15core.json","w"); js.write(json.dumps(res)); js.close()
2374
>>> CutW = { u: TQ.cutGE(CutY[u],14) for u in CutY }
>>> len(CutW)
243
>>> CutW = { u: d for u,d in CutW.items() if d!=[] }
>>> len(CutW)
114
>>> res["core"] = { u: (G._nodes[u][3]['lab'],CutW[u]) for u in CutW }
>>> js = open("Ter14core.json","w"); js.write(json.dumps(res)); js.close()
5176
```

* [[Example: Terror news cores visualization|papTervis]]