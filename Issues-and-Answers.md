Q: How to keep the client updated with remote changes?

A: Click the refresh button.  That's good enough, it doesn't need to automatically refresh with remote changes.  Of course, we need to account for the possibility of remote changes before committing any local changes to the server.

---

Q: How much info is accessible in the client?

A: As little as possible.  Most data, living on the server, should be viewed on the server.  Local only data should be viewed in the application that created the file (custom properties in SolidWorks).  The client is for viewing differences between local and server data.

---

Q: In what order should we perform our search?
For example, when we select AddNew on a directory (from the tree).

A: First, we need to find all of the files in this directory, and it's sub-directories.  Next, we will need to find dependents of all of these files.  Some of the dependent files will have already been added to the list.  Other dependent files may not be in the selected directory path, and therefore will need to be added to the list.  Once we have all the files, we need to run through again, and check for remote versions.  As we go, we append to a list of directories that may need to be created.

---

Q: What to do with files outside the work area (PWA)?

A1: Let the user either ignore them, or cancel the operation.

A2: For simplicity, we will report them, but ignore them.

---

Q: Recurse by default?

A: Yes. But, we may allow the user to choose, later in the development.

---

Q: How to identify SolidWorks dependencies that are actually virtual files (embedded)?

A:

---
