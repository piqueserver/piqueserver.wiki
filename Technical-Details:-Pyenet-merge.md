Using global variables for current_host is not the best way and it is a change which breaks some (connect?) behaviour which they are maintaining.

Instead, enet host can be gotten from ENetEvent from the intercept callback and then mapped to the cython Host class  using something like this:

http://stackoverflow.com/questions/12101958/keep-track-of-instances-in-python

So this for cython might be useful

https://github.com/cython/cython/blob/master/Cython/Includes/cpython/weakref.pxd