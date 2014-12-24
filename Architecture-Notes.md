##Storing Passwords
Python has a module (keyring) for accessing native password storing mechanisms on any OS.
C++ can access the Windows Password Vault, but C# makes it difficult.
I recently found a C# wrapper for the Windows Password Vault.  Haven't had a chance to try it yet:
http://www.developerfusion.com/code/4693/using-the-credential-management-api/

##SolidWorks API
The python code we found in OpenPLM is for ActivePython, which is a proprietary build of python.
C# seems to be most popular, but C++ is well supported and documented.

##Git
It turns out that stock Git won't work for us.  It puts a huge amount of data in the .git directory of your local working copy, even when you do a sparse checkout.  That  hidden directory contains the entire history of the repository, so it is larger than the current set of working files.
git-annex looks promising, but would be difficult to use as a library to our application.

##Subversion
Subversion is nice, but it has some limitations.  We can't delete stuff from the history, so the server side repository will grow quite large.  Also, replicating to multiple distributed servers is messy.

##librsync
I think that, for now, we should store plain files on the server.  One complete copy of every version of every file.  Later, after it is working, we could use librsync to conserve bandwidth by transferring only the file deltas.
Eventually, we could store deltas on the server.  By storing a single stack of deltas for each file, I think we could rebuild the stack, and remove old unwanted versions.
The best way to store deltas: Each un-released version would be a stack of deltas from the previously released version.  Each released version would be a delta of the stack of released versions.

##WebDAV
This seems like the only way to go, if we are storing plain files.  Maybe there is something better when we try using librsync.

##Backend/Metadata
Postgresql database?
Odoo?
Integrate with a CMIS?

##User Document Review
Copy files to another system for user review?
Create our own web application from scratch?
Write a module for Odoo that will talk to our independent database?
Implement the server side in Odoo?
Use OpenDocMan?
Use GrabCAD?
Use DropBox?
