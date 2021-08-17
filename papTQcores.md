# Temporal cores

## Computing temporal cores

```
from TQ import *

def degTQcores(G,prLevel=2):
   D = { u: G.TQnetDeg(u) for u in G._nodes }
   for u in G._nodes:
      if D[u] == []: D[u] = [G._info['time'] + (0,)]
   if prLevel<2: print("Deg =",D,"\n")
   Core = { u: TQ.cutLE(D[u],0) for u in G.nodes() }
   # core number = 0
   D = { u: TQ.cutGT(D[u],0) for u in G.nodes() }
   D = { u: d for u,d in D.items() if d!=[] }
   Dmin = { u: TQ.minval(D[u]) for u in D }
   step = 0
   while len(D)>0:
      step += 1
      dmin,u = min( (v,k) for k,v in Dmin.items() )
      if (step % 500 == 1) or (prLevel < 2):
         print("{0:3d}. dmin={1:3d}   node={2:4d}".format(step,dmin,u))
      core = TQ.cutEQ(D[u],dmin)
      Core[u] = TQ.sum(Core[u],core)
      change = TQ.setConst(core,-1)
      D[u] = TQ.cutGE(TQ.sum(D[u],change),dmin)
      if len(D[u])==0: del D[u]; del Dmin[u]
      else: Dmin[u] = TQ.minval(D[u])
      for link in G.star(u):
         v = G.twin(u,link)
         if not(v in D): continue
         chLink = TQ.extract(G.getLink(link,'tq'),change)
         if chLink==[]: continue
         diff = TQ.cutGE(TQ.sum(D[v],chLink),0)
         if len(diff)==0: del D[v]; del Dmin[v]
         else:
            D[v] = TQ.lower(diff,dmin)
            Dmin[v] = TQ.minval(D[v])
   print("{0:3d}. dmin={1:3d}   node={2:4d}".format(step,dmin,u))
   if prLevel<2: print("\n-----\nCore =",Core)
   return(Core)
```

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

# prLevel = 2 # basic reports
prLevel = 1 # detailed reports

fJSON = ndir+'/ConnectivityTest.json'

G = N.loadNetsJSON(fJSON); G.delLoops(); G.Info()
print("Temporal cores in: ",fJSON)
t1 = datetime.now()
print("started: ",t1.ctime(),"\n")
Core = cores.degTQcores(G,prLevel)
t2 = datetime.now()
print("\nfinished: ",t2.ctime(),"\ntime used: ", t2-t1)
```

```
>>> 
========== RESTART: D:\vlado\work\Python\graph\JSON\tcores\TQcores.py ==========

network:  ConnectivityTest 
 First example network (Fig. 5) from An algebraic approach ... 
simple= True  directed= False  org= 1  mode= 1  multirel= False  temporal= True 
nodes= 15  links= 20  arcs= 16  edges= 4
Tmin= 1  Tmax= 9
Temporal cores in:  D:/vlado/work/Python/graph/JSON/tcores/json/ConnectivityTest.json
started:  Tue Aug 10 21:57:46 2021 

Deg = {
 1: [(1, 9, 1)], 
 2: [(1, 3, 2), (3, 9, 3)], 
 3: [(1, 9, 1)], 
 4: [(1, 3, 2), (3, 9, 3)], 
 5: [(1, 5, 3), (5, 9, 2)], 
 6: [(1, 9, 2)], 
 7: [(1, 5, 4), (5, 7, 3), (7, 9, 4)], 
 8: [(1, 9, 4)], 
 9: [(1, 9, 4)], 
10: [(1, 9, 4)], 
11: [(1, 7, 3), (7, 9, 4)], 
12: [(1, 9, 0)], 
13: [(2, 8, 2)], 
14: [(2, 8, 2)], 
15: [(2, 8, 2)]} 

  1. dmin=  1   node=   1
  2. dmin=  1   node=   2
  3. dmin=  1   node=   3
  4. dmin=  1   node=   2
  5. dmin=  2   node=   4
  6. dmin=  2   node=   5
  7. dmin=  2   node=   6
  8. dmin=  2   node=  13
  9. dmin=  2   node=  14
 10. dmin=  2   node=  15
 11. dmin=  3   node=   7
 12. dmin=  3   node=   8
 13. dmin=  3   node=   9
 14. dmin=  3   node=  10
 15. dmin=  3   node=  11
 16. dmin=  4   node=   7
 17. dmin=  4   node=   8
 18. dmin=  4   node=   9
 19. dmin=  4   node=  10
 20. dmin=  4   node=  11
 20. dmin=  4   node=  11

-----
Core = {
 1: [(1, 9, 1)], 
 2: [(1, 9, 1)], 
 3: [(1, 9, 1)], 
 4: [(1, 9, 2)], 
 5: [(1, 9, 2)], 
 6: [(1, 9, 2)], 
 7: [(1, 7, 3), (7, 9, 4)], 
 8: [(1, 7, 3), (7, 9, 4)], 
 9: [(1, 7, 3), (7, 9, 4)], 
10: [(1, 7, 3), (7, 9, 4)], 
11: [(1, 7, 3), (7, 9, 4)], 
12: [(1, 9, 0)], 
13: [(2, 8, 2)], 
14: [(2, 8, 2)], 
15: [(2, 8, 2)]}

finished:  Tue Aug 10 21:57:46 2021 
time used:  0:00:00.138100
>>> 
```

```
>>> G._info
{'simple': True, 'directed': True, 'mode': 1, 'multirel': False, 'temporal': True, 
'network': 'ConnectivityTest', 
'title': 'First example network (Fig. 5) from An algebraic approach ...', 
'meta': [
  {'date': 'Wed Jun  4 14:20:02 2014', 'title': 'saved from Ianus to TEN'}, 
  {'date': 'Fri Sep 16 08:07:26 2016', 'title': 'saved from Ianus to netJSON'}],
'legends': 
  {'Tlabs': {'1': 't1', '2': 't2', '3': 't3', '4': 't4', '5': 't5', '6': 't6', '7': 't7', '8': 't8', '9': 't9'}},
'required': {'nodes': [], 'links': []},  
'trace': ['loadNetsJSON'], 
'time': (1, 9)}
```
```
>>> res = { "program": "TQcores", "date": datetime.now().ctime() }
>>> res["network"] = G._info["network"]
>>> res["time"] = G._info["time"]
>>> res["Tlabs"] = G._info["legends"]["Tlabs"]
>>> res["core"] = { u: (G._nodes[u][3]['lab'],Core[u]) for u in Core }
>>> res
{'program': 'TQcores', 'date': 'Wed Aug 11 01:46:38 2021', 'network': 'ConnectivityTest', 'time': (1, 9), 
'Tlabs': {'1': 't1', '2': 't2', '3': 't3', '4': 't4', '5': 't5', '6': 't6', '7': 't7', '8': 't8', '9': 't9'}, 
'core': {1: ('1', [(1, 9, 1)]), 2: ('2', [(1, 9, 1)]), 3: ('3', [(1, 9, 1)]), 4: ('4', [(1, 9, 2)]), 
5: ('5', [(1, 9, 2)]), 6: ('6', [(1, 9, 2)]), 7: ('7', [(1, 7, 3), (7, 9, 4)]), 8: ('8', [(1, 7, 3), (7, 9, 4)]),
9: ('9', [(1, 7, 3), (7, 9, 4)]), 10: ('10', [(1, 7, 3), (7, 9, 4)]), 11: ('11', [(1, 7, 3), (7, 9, 4)]), 
12: ('12', [(1, 9, 0)]), 13: ('13', [(2, 8, 2)]), 14: ('14', [(2, 8, 2)]), 15: ('15', [(2, 8, 2)])}}
>>> js = open("ExAcore.json","w"); js.write(json.dumps(res)); js.close()
```
## Visualization of temporal cores

```
> wdir <- "D:/vlado/work/Python/graph/JSON/tcores/"
> setwd(wdir)
> library(jsonlite)
> JSON <- paste(wdir,"ExAcore.json",sep="")
> Core <- fromJSON(JSON,flatten=TRUE)
> Tmin <- Core$time[1]; Tmax <- Core$time[2]
> titl <- Core$network
> C <- Core$core
> n <- length(C); m <- Tmax-Tmin+1
> T <- matrix(NA,nrow=n,ncol=m)
> # rownames(T) <- sapply(C,function(x) x[[1]])
> rownames(T) <- unlist(strsplit("abcdefghijklmno",""))
> 
> L <- unlist(Core$Tlabs)
> ind <- as.integer(names(L))
> cnam <- rep("",m); cnam[ind] <- unname(L)
> colnames(T) <- cnam
> 
> for(u in 1:n){
+   L <- C[[u]][[2]]
+   for(j in 1:nrow(L)){
+      tq <- L[j,]; s <- tq[1]; f <- tq[2]; v <- tq[3]
+      for(k in (s-Tmin+1):(f-Tmin)) T[u,k] <- v
+   }
+ }
> cs <- colSums(T,na.rm=TRUE)
> sum(cs!=0)
[1] 8
> rs <- rowSums(T,na.rm=TRUE)
> sum(rs!=0)
[1] 14
> table(T,useNA = "ifany")
T
   0    1    2    3    4 <NA> 
   8   24   42   30   10   21 
> dim(T)
[1] 15  9
> F <- T[,cs>0]
>
> d <- function(x,y){
+   x[is.na(x)] <- -1; y[is.na(y)] <- -1
+   return( sum(abs(x-y)/(1+pmax(1,x,y))))
+ }
> 
> Dist <- function(F){
+   n <- nrow(F); D <- matrix(0,nrow=n,ncol=n); k <- 0
+   rownames(D) <- rownames(F); D <- as.dist(D)
+   for(v in 1:(n-1)) for(u in (v+1):n) {k <- k+1; D[k] <- d(F[u,],F[v,])}
+   return(D)
+ }
> 
> D <- Dist(F)
> h <- hclust(D,method="complete")
> plot(h,hang=-1,cex=1,main="Example/Complete")
> h$order
 [1] 11 10  9  7  8  6  4  5 15 13 14 12  3  1  2
> h$labels
 [1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j" "k" "l" "m" "n" "o"
> Na <- h$labels[h$order]
> Na
 [1] "k" "j" "i" "g" "h" "f" "d" "e" "o" "m" "n" "l" "c" "a" "b"
> idx <- function(lab,h){i <- 0
+   for(j in h$order) {i <- i+1; if(h$labels[j]==lab) return(i)}
+   return(0)
+ }
> idx("f",h)
[1] 6
> idx("n",h)
[1] 11
> idx("x",h)
[1] 0
```
[[https://github.com/bavla/Cores/blob/master/tCores/test/ExampleDendro.png]]

https://github.com/bavla/Cores/wiki/papTervis

