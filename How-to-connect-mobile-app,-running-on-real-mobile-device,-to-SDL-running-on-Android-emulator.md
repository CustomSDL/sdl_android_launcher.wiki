**Note**: Emulator should already be started at this point. HMI should be started and connected according to [guide](https://github.com/CustomSDL/sdl_android_launcher/wiki/How-to-connect-HMI-from-host-machine-to-Android-SDL) at this step.

**Note**: You need to have any proxy tool. In this guide goproxy tool is taken as an example. So if you want to use another tool, you may skip steps 3 and 4, and run your proxy to use local port 12346, assuming the upstream HTTP proxy is localhost:12345.

1. If SDL library is running on emulator, you should perform some extra steps to allow external TCP connections.
First of all, locate ADB tool which is by default in your SDK folder:

Android/Sdk/platform-tools

2. Run the following command from terminal:

./adb forward tcp:12345 tcp:12345

This will redirect TCP port 12345 from your host machine to 12345 port of your emulated device.

https://developer.android.com/studio/command-line/adb#forwardports

3. Download and install goproxy tool on your host machine:

https://github.com/snail007/goproxy

**Note**: Installation of goproxy requires root privileges.

4. Once installed, run the following command in the terminal:

proxy tcp -p ":12346" -T tcp -P "localhost:12345"

5. On your Android device open SDL compatible application of your choice and specify TCP settings:

IP address - IP address of your host machine

Port - 12346

6. Try to connect your application to SDL. If forwarding setup is correct, then you will see the application on HMI screen:

![spt_on_hmi_screen](images/spt_on_hmi_screen.png)

