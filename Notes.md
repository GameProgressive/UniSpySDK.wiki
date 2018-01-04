### CRT Secure Warning Disable (Visual Studio > 2005)
* We define _CRT_SECURE_NO_WARNINGS on Visual Studio project for disable the insecure deprecation of Microsoft. Perheaps it could be fixed into a separate library and/or some files into Common SDK (A part of this work is already done on my old repo [here](https://github.com/arves100/retrospy-sdk)).

### Nintendo DS Build
* You must have NitroWifi (The Official Socketi implementation for Nintendo DS) in order to compile Nintendo DS builds. If you have this SDK, please contact any of the team members.

### Nintendo Wii Execution
* Nintendo Wii application builded with CW only works with NDEV unit, currently, HomeBrew Channel dosen't support NDEV application.
Additional HBC modification must be made in order to launch NDEV Apps.

### iPhone Execution
* GameSpy OpenSDK uses gsifopen (a wrapper of fopen for restricted platforms like iPhone), this function should be used in the whole SDK to make sure that RetroSpy SDK could write files into iPhone devices.

### GameSpy OpenSDK Changes
* OpenSDK's Competition SDK have a function called sciGetServiceUrl, witch i don't know his usage.
* OpenSDK's AuthService uses the "gameID" parametra on authentication (witch i think it makes GameSpy login with a specific game, however this is not included in our SDK). This should be ported to interact with Brigades SDK (the OpenSDK header is called AuthServiceOpen.h but it needs to be merged with the current AuthService.c, because OpenSDK shipped prebuilded libs of WebServices SDK)
