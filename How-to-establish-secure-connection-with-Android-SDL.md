1. Make sure you are using sdl_android_launcher from the [main Android branch](https://github.com/CustomSDL/sdl_android_launcher/tree/feature/android_sdl_port_poc). 
Build and deploy it to your emulator according to [previous guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-build-SDL-for-Android)

2. Get valid certificates. Assume that you have sdl_crt folder and mobile_crt folder.

3. Go to your sdl_crt folder from step 2. You should have 4 files for now. Run command "c_rehash ." It should generate symlinks in this folder.

4. In Android Studio, open Device File Explorer and navigate to your sdl_android_launcher "Files" folder (shown on MainActivity as External folder)

5. Create a folder "security" inside of your "Files" folder

**Note**. Currently android ini file contains the following reference to CA folder - %ANDROID_EXTERNAL_DIR%/security so you should provide exactly the same name to your folder. Also note that it is case sensitive.

6. Upload all files and symlinks from your sdl_crt folder from step 3 into "security" folder:

![security_folder](images/security_folder.png)

6.1. In a terminal, connect to the same emulator shell using [ADB tool](https://developer.android.com/studio/command-line/adb):
```
adb shell
```

6.2. Navigate to the security folder from step 6 (for example):
```
cd /data/user/0/org.luxoft.sdl_core/files/security/
```

6.3. Reset the [security context](https://fedoraproject.org/wiki/Security_context#:~:text=A%20security%20context%2C%20or%20security,given%20resource%20should%20be%20accessed.) for all uploaded files:
```
restorecon -v -R *
```

6.4 Exit from a shell by pressing Ctrl+D

7. Start SDL and connect it to HMI according to corresponding [guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-HMI-from-host-machine-to-Android-SDL).

8. Copy file "spt_credential.pem" from your mobile_crt folder to your device with SPT (for example to SD card)

9. Run SDL-compatible application 

10. Specify IP and port of your sdl_android_launcher instance to connect (see guides for [mobile device](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-mobile-app-to-SDL-running-on-Android-emulator) and [Android emulator](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-mobile-app,-running-on-one-Android-emulator,-to-SDL-running-on-another-Android-emulator)). Also specify AppId = spt (this is a hardcoded value from certificates). Then click "More Options" and mark option "External Certificate" and choose "spt_credential.pem" with the button "..." near  "Select certificate" row.  Note that you also can choose "Enable secure RPC Service" now and skip steps 11-12. Click OK and connect to SDL.

11. Once the connection is established, go to the menu "More Options".

12. Mark option "Enable secure RPC Service".

13. Now you can send any RPC with the option "encrypted" and make sure that you can see "Protected: true" in the corresponding response.

![encrypted_command](images/encrypted_command.png)

14. You also can start a secure service for audio or video streaming from the menu "Stream Services" (see a corresponding [guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-start-video-and-audio-streaming-with-Android-SDL)).
