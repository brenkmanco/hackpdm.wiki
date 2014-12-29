I did some simple testing with librsync.  I used a python wrapper of librsync, on Linux.  Here's a summary of the results:

For the SLDPRT file type:
 - number of versions = 11
 - average version size = 1,390 KB
 - average delta size = 941 KB
 - average time to calculate delta = 0.1 sec
 - average storage improvement = 32%
 - Asphalt Zipper repository stats
  - version count = 20,804
  - average size = 601 KB
  - max size = 166,352 KB

For the SLDASM file type:
 - number of versions = 29
 - average version size = 43.6 MB
 - average delta size = 41.6 MB
 - average time to calculate delta = 4.3 sec
 - average storage improvement = 5%
 - Asphalt Zipper repository stats
  - version count = 11,256
  - average size = 3,614 KB
  - max size = 119,700 KB

For the SLDDRW file type:
 - number of versions = 29
 - average version size = 43.6 MB
 - average delta size = 6.6 MB
 - average time to calculate delta = 0.4 sec
 - average storage improvement = 85%
 - Asphalt Zipper repository stats
  - version count = 17,275
  - average size = 1,310 KB
  - max size = 161,220 KB

I don't think 5% storage improvement is worth the extra time spent calculating a delta.  Maybe we should not delta certain file types (e.g. no deltas for SLDASM).
