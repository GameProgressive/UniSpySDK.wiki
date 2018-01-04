### CRT Secure Warning Disable (Visual Studio > 2005)
* We define _CRT_SECURE_NO_WARNINGS on Visual Studio project for disable the insecure deprecation of Microsoft. Perheaps it could be fixed into a separate library and/or some files into Common SDK (A part of this work is already done on my old repo [here](https://github.com/arves100/retrospy-sdk)).

### Nintendo DS Build
* If you try to build Nintendo DS apps, you will get > Missing NitroWifi.h
NitroWifi is a DS Socket implementation for Nintendo DS created by Nintendo, if you own such SDK (or you created an "alternative" version that is compatible with Official DS SDK, please contact any of the team members.

### Nintendo Wii Execution
* Nintendo Wii application builded with Official SDK were ment to be tested with the "NDEV" Unit (That is the Development Console of Nintendo Wii), this kind of application dosen't work on a Retail Wii because HomeBrew Channel dosen't support them. (I also tryed launching them from exploits like LetterBomb, but still no results).
Additional HBC modification must be made in order to launch NDEV Apps (HackMii released an Open-Source edition of the HomeBrew Channel, perhaps someone could edit it? Or, create any converter that converts RVT ELFs to RVL ELFs?).

### iPhone Execution
* GameSpy OpenSDK uses gsifopen, a wrapper of fopen for restricted platforms like iPhone), this function should be used in the whole SDK to make sure that RetroSpy SDK could write files into iPhone devices.

### GameSpy OpenSDK Changes
* OpenSDK's Competition SDK have a function called sciGetServiceUrl, i don't know what is it.
* OpenSDK's AuthService uses the "gameID" parametra on the authentication (witch i think it makes GameSpy login with a specific game, howerer this is not included in our SDK). This should be ported to interact with Brigades SDK (the file is included as AuthServiceOpen.h but it needs to be merged with the current AuthService.c, because OpenSDK shipped prebuilded libs of WebServices SDK)
