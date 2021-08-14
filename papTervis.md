# Example: Terror news cores visualization

In R
```
> wdir <- "D:/vlado/work/Python/graph/JSON/tcores/"
> setwd(wdir)
> library(jsonlite)
> JSON <- paste(wdir,"terror/Ter12core.json",sep="")
> Core <- fromJSON(JSON,flatten=TRUE)
> Tmin <- Core$time[1]; Tmax <- Core$time[2]
> titl <- Core$network
> C <- Core$core
> n <- length(C); m <- Tmax-Tmin
> T <- matrix(NA,nrow=n,ncol=m)
> rownames(T) <- sapply(C,function(x) x[[1]])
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
> 
> cs <- colSums(T,na.rm=TRUE)
> sum(cs!=0)
[1] 5
> rs <- rowSums(T,na.rm=TRUE)
> sum(rs!=0)
[1] 243
> table(T,useNA = "ifany")
T
   12    13    14    16    17  <NA> 
  147    69    82    17    18 15705 
> dim(T)
[1] 243  66
> F12 <- T[,cs>0]
> F12[1:12,]
            sep-11 sep-12 sep-16 sep-26 oct-11
500             NA     17     NA     NA     NA
a.m.            NA     12     NA     NA     NA
act             NA     14     NA     NA     NA
action          NA     12     NA     NA     NA
afghanistan     NA     NA     NA     16     NA
agency          12     13     NA     NA     NA
air             12     14     NA     NA     NA
aircraft        12     14     NA     NA     NA
airline         NA     14     NA     NA     NA
airliner        NA     13     NA     NA     NA
airplane        12     13     NA     NA     NA
airport         12     14     NA     NA     NA 
```

```
> d <- function(x,y){
+   x[is.na(x)] <- -1; y[is.na(y)] <- -1
+   return( sum(abs(x-y)/(1+pmax(1,x,y))))
+ }
> d(F12[1,],F12[6,])
[1] 1.222222
> Dist <- function(F){
+   n <- nrow(F); D <- matrix(0,nrow=n,ncol=n); k <- 0
+   rownames(D) <- rownames(F); D <- as.dist(D)
+   for(v in 1:(n-1)) for(u in (v+1):n) {k <- k+1; D[k] <- d(F[u,],F[v,])}
+   return(D)
+ }
> D <- Dist(F12)
> D[1:8]
[1] 0.2777778 0.1666667 0.2777778 2.0000000 1.2222222 1.1666667 1.1666667 0.1666667
```

```
> library(pheatmap)
> pal <- colorRampPalette(c("white","navy"))(n=55)
> pheatmap(F12,cluster_cols=FALSE,clustering_distance_rows=D,col=pal[6:55],na_col="white",
+  cellwidth=15,cellheight=12,lwd=0.5,fontsize=8,filename="test12.pdf")
```

```
> h <- hclust(D,method="complete")
> plot(h,hang=-1,cex=1,main="Terror cores 12/Complete")
> G <- F12[h$order,]
> pheatmap(G,cluster_cols=FALSE,cluster_rows=FALSE,col=pal[6:55],na_col="white",
+ cellwidth=15,cellheight=12,lwd=0.5,fontsize=8,filename="test12a.pdf")
```

[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terror12cores.png]]

```
> hm <- function(G,file=NA,na_col="white",
+   col=colorRampPalette(c("white","navy"))(n=55)[6:55]){
+   pheatmap(G,cluster_cols=FALSE,cluster_rows=FALSE,col=col,na_col=na_col,
+   cellwidth=15,cellheight=12,lwd=0.5,fontsize=8,filename=file)
+ }
> hm(G[21:60,])
```
[[https://github.com/bavla/Cores/blob/master/tCores/Terror/cut21-60.png]]

```
> D <- Dist(F6)
> h <- hclust(D,method="complete")
> pdf("terr6Bdendro.pdf",width=50,height=7,bg="white",paper="special")# ,colormodel="cmyk") 
> plot(h,hang=-1,cex=0.12,lwd=0.1,main="Terror cores 6/Complete")
> dev.off()
```
[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6dendro.png]]

[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6dendcut.png]]
[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6cut.png]]
<!-- <img src="https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6dendcut.png" alt="Terror 6 Cut" width="300"> -->

[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6dendcutB.png]]
[[https://github.com/bavla/Cores/blob/master/tCores/Terror/terr6cutB.png]]

Using command like `hm(G[c(53,127,38,215,147),])` we can display TQs of selected units.

I first tried procedures `heatmap` and `heatmap.2` but I had problems - the row labels were not aligned with rows of the picture.
```
> heatmap(G[1:62,],Colv=NA,Rowv=NA,col=pal[6:55],main="heatmap")
> library(gplots)
> heatmap.2(G[1:62,],dendrogram="none",Colv=NA,Rowv=NA,col=pal[6:55],
+ density.info="none",trace="none",main="heatmap")
```
