### CRT Secure Warning Disable (Visual Studio > 2005)
* We define _CRT_SECURE_NO_WARNINGS on Visual Studio project for disable fopen,strcpy,etc.. deprecation from Microsoft (it could be fixed?)

### Nintendo DS Build
* <a name="nitrowifi">If you try to build Nintendo DS apps, you will get > Missing NitroWifi.h > NitroWifi SDK is a DS Socket implementation for Nintendo DS (shipped from Nintendo), if you own such SDK, please contact any of the team members</a>

### Nintendo Wii Execution
* <a name="rvlelf">Nintendo WII application builded with Official SDK target the "NDEV" Platform, that is the Development Console of Nintendo Wii, this application dosen't work on Retail Wii because HomeBrew Channel dosen't support them. Addition HBC edition must be done in order to launch NDEV Apps (there's Open HomeBrew Channel, perhaps someone could edit it?)</a>

### iPhone Execution
* <a name="iphonefopen">GameSpy OpenSDK uses gsifopen for wrapper fopen on restricted platforms like iPhone, need must be ported if the SDK will be compatible with iPhone</a>
* OpenSDK's Competition SDK have a function called sciGetServiceUrl that i don't know it's usage
* Never AuthService also uses "gameID" parametra witch i think is used to login with a specified gameID (file is included as AuthServiceOpen.h but it needs to be merged with the current AuthService.c)
