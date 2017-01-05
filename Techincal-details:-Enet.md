Enet 1.3.3 (git commit id `ee869ab08ade3dae6a6c5ffb0ef1ed1c61d1a709`) is used (patched) with upstream pyenet from https://github.com/aresch/pyenet/ (patched)

patches for enet: `receiveCallback` only

patches for pyenet: `receiveCallback`, `Socket.send` and misc (`Peer.__hash__`, `Address.host` behaviour)

The need in patch is not needed since Enet 1.3.6 because that's the version they've implemented intercept callback in 

Pyenet as a package: https://pypi.python.org/pypi/pyenet https://github.com/swalladge/pyenet

Patches are in `pyenet/pyspades-*.patch`

Links: https://github.com/lsalzman/enet