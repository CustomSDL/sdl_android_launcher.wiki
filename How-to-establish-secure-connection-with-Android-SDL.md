1. Make sure you are using sdl_android_launcher from the [main Android branch](https://github.com/CustomSDL/sdl_android_launcher/tree/feature/android_sdl_port_poc). 
Build and deploy it to your emulator at this step.

2. Make sure that you have copied actual version of androidSmartDeviceLink.ini file to External folder on emulator with running instance of SDL.

3. Make sure that you have copied actual versions of all shared libraries from sdl_android_launcher/app/.cxx/cmake/debug/x86_64/src/appMain/*.so to External folder on emulator with running instance of SDL.

4. Get valid certificates. Assume that you have sdl_crt folder and mobile_crt folder.

5. Go to your sdl_crt folder from step 4. You should have 4 files for now. Run command "c_rehash ." It should generate symlinks in this folder.

6. In Android Studio, open Device File Explorer and navigate to your sdl_android_launcher "Files" folder (shown on MainActivity as External folder)

7. Create a folder "security" inside of your "Files" folder

**Note**. Currently android ini file contains the following reference to CA folder - %ANDROID_EXTERNAL_DIR%/security so you should provide exactly the same name to your folder. Also note that it is case sensitive.

8. Upload all files and symlinks from your sdl_crt folder from step 5 into "security" folder:

![security_folder](images/security_folder.png)

8.1. In a terminal, connect to the same emulator shell using [ADB tool](https://developer.android.com/studio/command-line/adb):
```
adb shell
```

8.2. Navigate to the security folder from step 8 (for example):
```
cd /data/user/0/org.luxoft.sdl_core/files/security/
```

8.3. Reset the [security context](https://fedoraproject.org/wiki/Security_context#:~:text=A%20security%20context%2C%20or%20security,given%20resource%20should%20be%20accessed.) for all uploaded files:
```
restorecon -v -R *
```

8.4 Exit from shell by pressing Ctrl+D

9. Start SDL and connect it to HMI according to corresponding [guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-HMI-from-host-machine-to-Android-SDL).

10. Copy file "spt_credential.pem" from your mobile_crt folder to your device with SPT (for example to SD card)

11. Run SDL-compatible application 

12. Specify IP and port of your sdl_android_launcher instance to connect (see guides for [mobile device](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-mobile-app-to-SDL-running-on-Android-emulator) and [Android emulator](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-mobile-app,-running-on-one-Android-emulator,-to-SDL-running-on-another-Android-emulator)). Also specify AppId = spt (this is a hardcoded value from certificates). Than click "More Options" and mark option "External Certificate" and choose "spt_credential.pem" with button "..." near  "Select certificate" row.  Note that you also can choose "Enable secure RPC Service" now and skip steps 13-14. Click OK and connect to SDL.

13. Once connection is established, go to menu "More Options".

14. Mark option "Enable secure RPC Service".

15. Now you can send any RPC with option "encrypted" and make sure that you can see "Protected: true" in corresponding response.

![encrypted_command](images/encrypted_command.png)

16. You also can start secure service for audio or video streaming from menu "Stream Services" (see corresponding [guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-start-video-and-audio-streaming-with-Android-SDL)).
