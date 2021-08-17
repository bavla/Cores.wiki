# Visualization

Manual correction in JSON Tmax 2018 -> 2019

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
```

