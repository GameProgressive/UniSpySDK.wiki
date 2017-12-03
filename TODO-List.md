# TODO List
* Never AuthService also uses "gameID" parametra (file is included as AuthServiceOpen.h but it needs to be merged with the current AuthService.c)
* Add documentation like GameSpy OpenSDK
* Add Header license like GameSpy OpenSDK
* GameSpy OpenSDK uses gsifopen for wrapper fopen on restricted platforms like iPhone, need must be ported if the SDK will be compatible with iPhone
* OpenSDK's Competition SDK have a function called sciGetServiceUrl
* OpenSDK's Competition SDK have sciGetPlatformId for checking the current Platform (maybe it's used to allow Platform-specific servers). It needs to be ported that also require some edit in the current Competition SDK
* Fix the XCode project
* Create a common Makefile for Linux,PS2,PS3,PSP,DS,WII
* Fix the C# Wrapper
* Add a JAVA Wrapper
* Create projects for Xbox, Xbox360, PS2 ProDG, PS3 ProDG, PSP ProDG
* Fix HTTP processor with newer algorithm (RSA,EDCSA_AES,etc...) or add OpenSSL integration
* Perheaps create project files for newer console? (Wii U, 3DS, Switch, PS4, Xbox One and PSVita)