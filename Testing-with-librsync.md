How to use librsync:

 - 'Write a signature to the database for every file version
 - 'Upload a delta to the file server (webdav) for every file version
  - 'Based on the original version?
    - 'Not efficient
    - 'Only apply one patch
    - 'Delete any delta to trim history
    - 'Okay for files with few changes, and no releases
  - 'Based on the previous version?
    - 'Very efficient
    - 'Apply patches from every version
    - 'Rebuild all version deltas to trim history
    - 'Okay for files with many changes, and no releases
  - 'Based on the previous released version?
    - 'Efficient enough
    - 'Apply patches from released versions and from versions following the most recent release
    - 'Delete intermediate version deltas (between releases), to trim history
    - 'Okay for files receiving regular releases
 - 'Download and apply deltas to local files
  - 'If the file exists locally
    - 'Determine its version
      - 'Store a list of file versions locally?
      - 'Store version checksums on the server, and compare to the local file?
      - 'Select version from db, based on signature?
    - 'Get succeeding deltas
  - 'If the file doesn't exist locally
    - 'Download original version, and all deltas

As you can see, I still have some questions.  I can answer those, when I have answers to these:

 - 'How long to apply patches?
 - 'How long to calculate a checksum?
 - 'How long to calculate a signature?
 - 'How large is a signature?  Can it be stored in a byte field in the db?
 - 'Can we patch, signature, and delta large files without holding them in memory?  Does that even matter?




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

The deltas are bigger than I expected.  Downloading all deltas to build the latest version is unworkable.  We would need to do something like one of the following things:
 - Do some server side processing to build and deliver a delta for the client's specific version span
 - Make the server store the latest version of the file, and keep deltas to build older versions
   - Would we have to calculate a delta, the upload both the current version and the delta?
   - This would be more bandwidth intensive, but wouldn't require any coding on the server side
 - Look at how apache's dav_svn module works, and maybe adapt it?
   - This would probably make it more difficult to put the server on a Synology NAS box
