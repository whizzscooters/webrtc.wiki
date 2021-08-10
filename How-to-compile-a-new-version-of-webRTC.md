## Prerequisite

* Ubuntu 20.10 with at least 50 GB space, or Debian (10 or newer). For computing power I allocated 4 GB ram and 4 cores of my 3rd Gen Ryzen 7 processor, did not experiment around but this is quite ok.
* Good networking. A lot of time is going to be spent cloning repositories, so you need the networking or the patience.
* Time: Depending on your setup and mostly your network speed, you will need a few hours to pull all sources and compile them.

Note that in case this guide gets outdated that the reason for the specific Ubuntu version is because of the script run when building. You can check what it supports through the script here: https://source.chromium.org/chromium/chromium/src/+/master:build/install-build-deps.sh

## Steps

Generally what needs to be done is to pull the sources. Google has packaged a few tools needed and some scripts to make this much easier.

### Setting up Ubuntu

Build tools are not needed as they are packaged by Google. However as we will be running some Python scripts so we need Python. Install the package `python-is-python2` by running the command: `sudo apt-get install python-is-python2`.



## References

Here are references I used when compiling webRTC:
* https://medium.com/xamarin-webrtc/compiling-the-android-webrtc-library-7f6e6bcda9c9
* https://webrtc.googlesource.com/src/+/refs/heads/main/docs/native-code/development/index.md
* https://webrtc.googlesource.com/src/+/refs/heads/main/docs/native-code/android/index.md
* https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/android_build_instructions.md
* https://webrtc.github.io/webrtc-org/native-code/development/
* Google's announcements are here, to tell when a new stable release is out: https://groups.google.com/g/discuss-webrtc/search?q=psa