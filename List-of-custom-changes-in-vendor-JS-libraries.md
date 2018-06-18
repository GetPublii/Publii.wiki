These changes are stored here for a reference (in order to avoid removing some files without a reason).

# TinyMCE

* Custom changes inside the image plugin - for using custom classes for the figure element
* Custom changes inside the autosave plugin - for using custom ID in the local storage
* Custom changes inside the table plugin - for using adding paragraph after the table
* Custom changes inside the media plugin - for using custom figure wrappers and fix the protocol-less issues

# FTP node module

* `socket.setKeepAlive(true)` -> `socket.setKeepAlive(false)`

Moved to the custom modules section in the back-end in order to avoid issues with future package updates.