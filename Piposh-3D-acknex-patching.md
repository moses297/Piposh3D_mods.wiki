Piposh 3D was created using the A5 engine, probably in the freeware version since all of the sources are available.

There are currently 4 known patching needs to be done in order for the game to better support the new mod requirements
1. Bypass the `.WDL` change detection (Done ✅)
2. Bypass the self `.exe` change detection (Done ✅)
3. Change the hard-coded resolution to be any possible resolution (In progress)
4. Change the amount of allocated ram for the game to more than `40MB` (which currently prevents from loading high-res textures)

**Bypassing the .WDL change-detection**

**Bypassing the .exe change-detection**

**Changing the resolution inside the engine**
Current state - when opened in IDA inside function sub_429D30 (0x429d30) there is the assumed read from memory (0x04725CB0) that hold the string DD640x480x16 or any other resolution ranging from 640x480 to 1024x768

In address 0x00426FB0 we can see a _sprintf call with the dd%dx%dx value, probably where the resolution string is set.

`      _snprintf((char *)v1, 0xCu, "dd%dx%d", *(_DWORD *)(v1 + 20), *(_DWORD *)(v1 + 24));`