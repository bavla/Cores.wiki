# Creating normalized bibliographic temporal network

```
>>> gdir = 'c:/users/batagelj/work/python/graph/Nets'
>>> wdir = 'c:/users/batagelj/work/python/graph/Nets/bib'
>>> ndir = 'c:/users/batagelj/work/python/graph/JSON/SN5'
>>> import sys, os, datetime, json
>>> sys.path = [gdir]+sys.path; os.chdir(wdir)
>>> from Nets import Network as N
>>> import TQ
>>> file = ndir+'/WAcCum.json'
>>> WA = N.loadNetJSON(file)
>>> WAn = WA.TQnormal()
>>> Cc = WAn.TQtwo2oneCols()
>>> fjson = 'CcTest.json'
>>> Cc.saveNetJSON(fjson,indent=2)
```