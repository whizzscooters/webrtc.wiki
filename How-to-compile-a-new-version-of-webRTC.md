## Prerequisite

* Ubuntu 20.10 with at least 50 GB space, or Debian (10 or newer). For computing power I allocated 4 GB ram and 4 cores of my 3rd Gen Ryzen 7 processor, did not experiment around but this is quite ok.
* Good networking. A lot of time is going to be spent cloning repositories, so you need the networking or the patience.
* Time: Depending on your setup and mostly your network speed, you will need a few hours to pull all sources and compile them.

Note that in case this guide gets outdated that the reason for the specific Ubuntu version is because of the script run when building. You can check what it supports through the script here: https://source.chromium.org/chromium/chromium/src/+/master:build/install-build-deps.sh

## Steps

Generally what needs to be done is to pull the sources. Google has packaged a few tools needed and some scripts to make this much easier.

### Setting up Ubuntu

Build tools are not needed as they are packaged by Google. However as we will be running some Python scripts so we need Python. Install the package `python-is-python2` by running the command: `sudo apt-get install python-is-python2`.

Install the [Chromium depot tools](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up)

Create a directory somewhere to contain all the sources.

Run the following commands (one by one) to download the sources of webRTC:

```
fetch --nohooks webrtc_android
gclient sync
```

This is going to take a while, so go do something else and leave your computer connected to the Internet. In fact this step is what takes the most amount of time.

After you are done running these commands, we need to install some libraries. Run the shell script: `./src/build/install-build-deps.sh`. Note that if you are not on a supported OS, this shell script will fail.

Once done, you now have the latest version of the sources. What is essentially there is a git repository of the sources, so if we need a particular version of the sources we can run git checkouts. The best way to do this is to checkout a branch head of the repository that corresponds to a Chrome browser release, since this is equivalent to a stable release. To do so, browse their [Google group for PSAs](https://groups.google.com/g/discuss-webrtc/search?q=psa). Find the latest browser release. For example, the M92 browser release has a title of: WebRTC M92 Release Notes. In the announcement, it will have a link to the branch head the release uses, in this case `branch-heads/4515`. Run `git checkout <insert branch head name>` and run another `gclient sync`.

Now, all we need to do is run the included Python file to compile an aar file: `python ./src/tools_webrtc/android/build_aar.py` This will take some time, but if the computer has strong enough processor, enough RAM is included and enough cores are provided, this should not take too long.

The output file will be in the root of the src folder, `libwebrtc.aar`. Extract that out of the VM ([Justbeamit](https://justbeamit.com/) is one way), and update the libwebrtc.aar in the repository. Update the jitpack.yml under the -Dversion option and the pom.xml under the version tag, then create a Github release, all with the same name as the release name (For example M92). Once done, head to [jitpack](https://jitpack.io/#whizzscooters/webrtc) to check if the build is successful.

## References

Here are references I used when compiling webRTC:
* https://medium.com/xamarin-webrtc/compiling-the-android-webrtc-library-7f6e6bcda9c9
* https://webrtc.googlesource.com/src/+/refs/heads/main/docs/native-code/development/index.md
* https://webrtc.googlesource.com/src/+/refs/heads/main/docs/native-code/android/index.md
* https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/android_build_instructions.md
* https://webrtc.github.io/webrtc-org/native-code/development/
* Google's announcements are here, to tell when a new stable release is out: https://groups.google.com/g/discuss-webrtc/search?q=psa