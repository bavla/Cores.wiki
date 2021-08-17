# Visualization

Manual correction in JSON Tmax 2018 -> 2019

## Heatmap

In R
```
> wdir <- "D:/vlado/work/Python/graph/JSON/tcores/"
> setwd(wdir)
> library(jsonlite)
> JSON <- paste(wdir,"SocNet/SNAllPscore.json",sep="")
> Core <- fromJSON(JSON,flatten=TRUE)
> Tmin <- Core$time[1]; Tmax <- Core$time[2]
> titl <- Core$network
> C <- Core$core
> n <- length(C); m <- Tmax-Tmin
> T <- matrix(NA,nrow=n,ncol=m)
> dim(T)
[1] 93011   125
> rownames(T) <- sapply(C,function(x) x[[1]])
> L <- unlist(Core$Tlabs)
> length(L)
[1] 125
> ind <- as.integer(names(L))-1893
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
[1] 80
> SF <- c(
+  'BORGATTI_S', 'EVERETT_M', 'FOWLER_J', 'CHRISTAK_N', 'PATTISON_P', 'ROBINS_G',
+  'OHARA_K', 'BARABASI_A', 'LISBOA_E', 'COUTINHO_C', 'GRABOWSK_A', 'KOSINSKI_R',
+  'LATKIN_C', 'DAVEY-RO_M', 'MEYBODI_M', 'REZVANIA_A', 'BATAGELJ_V', 'DOREIAN_P',
+  'FERLIGOJ_A', 'MRVAR_A', 'LITWIN_H', 'STOECKEL_K', 'VALENTE_T', 'AGUILLO_I',
+  'ORTEGA_J', 'ARENTZE_T', 'TIMMERMA_H', 'STEINHAU_H', 'METZKE_C', 'TOBIN_K',
+  'BRODKA_P', 'KAZIENKO_P', 'NGUYEN_H', 'VASILAKO_A', 'NEWMAN_M', 'PATACCHI_E',
+  'KRAUSE_J', 'CROFT_D', 'JAMES_R', 'AGGARWAL_C', 'KANDHWAY_K', 'THOVEX_C',
+  'KURI_J', 'TRICHET_F', 'CHELMIS_C', 'PRASANNA_V', 'ABBASI_A', 'ALBERT_R', 
+  'KILLWORT_P', 'BERNARD_H', 'STATTNER_E', 'COLLARD_M', 'LEYDESDO_L', 
+  'VANDENBE_P', 'ALTMANN_J', 'BLACHNIO_A', 'CRANMER_S', 'DESMARAI_B', 'FAUST_K',
+  'WASSERMA_S', 'SKVORETZ_J', 'FARARO_T', 'GIANNAKI_G' )
>
> nam <- rownames(T)
> ii <- which(nam %in% SF)  
> length(ii)
[1] 63
> ii
 [1]    31   105   122   186   207   406   497   515   529  1019  1027  1475  1498
[14]  1516  1522  1670  1707  1708  1719  1911  2321  2781  2814  3531  3532  3595
[27]  3787  5453  5567  5568  5582  5695  6388  7234  8193  8378  8709  8773  8984
[40] 13323 15155 17225 24309 24633 24657 24665 26027 27627 27658 27877 29023 30661
[53] 32983 33484 33485 33634 33947 34832 35813 35814 49937 52293 71495
> 
> H <- T[ii,]
> cs <- colSums(H,na.rm=TRUE)
> sum(cs!=0)
[1] 43
> K <- H[,cs>0]
> dim(K)
[1] 63 43
> ps <- K[,43]
> or <- order(ps,decreasing=TRUE)
> G <- K[or,]
> library(pheatmap)
> hm <- function(G,file=NA,na_col="white",
+   col=colorRampPalette(c("white","navy"))(n=55)[6:55]){
+   pheatmap(G,cluster_cols=FALSE,cluster_rows=FALSE,col=col,na_col=na_col,
+   cellwidth=12,cellheight=10,lwd=0.5,fontsize=6,filename=file)
+ }
> hm(G)
> hm(G,file="SNApsCores.pdf")
```
## Histograms

```
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
> which(nam %in% c("BORGATTI_S"))
[1] 31
> siHist(C[[31]],1987,2018,ylim=c(0,25))
> which(nam %in% c("DOREIAN_P"))
[1] 1911
> DV <- paste(nam[31],"\n",nam[1911],sep="")
> coHist(C[[31]],C[[1911]],1983,2018,lab=DV,cex.lab=1,ylab=20,ylim=c(0,25))
> coHist(C[[31]],C[[1911]],1983,2018,lab=DV,cex.lab=1,ylab=20,ylim=c(0,25),PDF="BorDor.pdf")
```
[[https://github.com/bavla/Cores/blob/master/tCores/SocNet/BorDor.png]]
