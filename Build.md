# Get the source code
## Syncing and building a release tag

Releases are tagged in git with the release version number.
Note: You cannot commit to a release tag. This is purely for acquiring the sources that went into a release build.

### Make sure you have all the release tag information in your checkout.
```
git fetch --tags
```
### Checkout whatever version you need (known versions can be seen with 'git show-ref --tags')
```
git checkout -b your_release_branch 34.0.1847.9  # or more explicitly, tags/34.0.1847.9
gclient sync --with_branch_heads --with_tags (--force => may need sometimes..)
```
https://www.chromium.org/developers/how-tos/get-the-code/working-with-release-branches



# CrOS build

## Build CrOS and create a build image
```
host $ cd $HOME/chromiumos
host $ cros_sdk --enter --chrome_root=$HOME/chromium  

You are in /home/joone/trunk/src/scripts

chroot $ export BOARD=amd64-generic  # or peppy or peppy_freon or strago
chroot $ ./setup_board --board=${BOARD}   # just one time
chroot $ export CHROME_ORIGIN=LOCAL_SOURCE
chroot $ cros_workon start --board=$BOARD chromeos-chrome  # or cros_workon-amd64-generic start chromeos-chrome, just one time
chroot $ ./build_packages --board=${BOARD} --accept_licenses="*"
chroot $ ./build_image --board=${BOARD} --noenable_rootfs_verification test 
```
### Using chroot
cros_sdk:make_chroot: All set up.  To enter the chroot, run:
```
$ cros_sdk --enter 
```
CAUTION: Do *NOT* rm -rf the chroot directory; if there are stale bind
mounts you may end up deleting your source tree too.  To unmount and
delete the chroot cleanly, use:
```
$ cros_sdk --delete 
```
Sometimes, we need to delete the chroot when there is any conflict while updating the chroot.
## Update
```
host $ cd $HOME/git/chromium/src
host $ git pull
host $ gclient sync
host $ cd $HOME/chromiumos
host $ repo rsync
host $ cros_sdk --enter --chrome_root=$HOME/git/chromium 
chroot $ ~/trunk/src/scripts/update_chroot
chroot $ export BOARD=amd64-generic
chroot $ export CHROME_ORIGIN=LOCAL_SOURCE
chroot $ ./setup_board --board=${BOARD}
```

### Make a bootable usb drive
```
chroot $ cros flash usb:// $(./get_latest_image.sh --board=${BOARD})/chromiumos_test_image.bin
```

## Another way to build CrOS
```

$ cd ~/git/chromium/src
$ export BOARD=amd64-generic  # or peppy or peppy_freon or strago
$ cros chrome-sdk --board=$BOARD --nogoma
crsdk$ gn gen out_$SDK_BOARD/Release --args="$GN_ARGS"
crsdk$ ninja -C out_${SDK_BOARD}/Release -j48 chrome
```
You can edit the args with:
```
crsdk$ gn args out_$SDK_BOARD/Release
```

https://chromium.googlesource.com/chromiumos/docs/+/master/simple_chrome_workflow.md

## Running a local build on Chromebook
Under CrOS welcome screen.

```
host# ssh root@192.168.0.10 (chromebook IP address)
cros$ cd /opt/google/chrome/
cros$ mount -o remount,rw /    
cros$ mkdir out                
cros$ mkdir bin                
cros$ chown chronos:chronos out
cros$ touch /var/run/disable_chrome_restart
cros$ restart ui
cros$ su chronos
cros$ sshfs joone@your_desktop_ip:/home/joone/git/cros/chroot/var/cache/chromeos-chrome/chrome-src/src/out_amd64-generic/Release/ /opt/google/chrome/out/

cros$ cd out
cros$ XDG_RUNTIME_DIR=/run/chrome ./chrome --ui-prioritize-in-gpu-process --use-gl=egl --user-data-dir=/home/chronos/ --bwsi --login-user='$guest' --login-profile=user --incognito --proxy-auto-detect --use-cras --enable-wayland-server --enable-hardware-overlays="single-fullscreen,single-on-top" --enable-drm-atomic http://mozilla.org

```
## Build only chromium in chroot
```
chroot $ cd ~/chrome_root/src/
chroot $ ninja -C c/Release chrome mash:all mus_demo ozone_demo
```

## Test
ash_unittests display_unittests cc_unittests service_unittest browser_tests

## References
* http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser
* http://www.chromium.org/chromium-os/poking-around-your-chrome-os-device
* http://www.chromium.org/chromium-os/developer-guide#TOC-Making-changes-to-packages-whose-source-code-is-checked-into-Chromium-OS-git-repositories### Using chroot
cros_sdk:make_chroot: All set up.  To enter the chroot, run:
```
$ cros_sdk --enter 
```
CAUTION: Do *NOT* rm -rf the chroot directory; if there are stale bind
mounts you may end up deleting your source tree too.  To unmount and
delete the chroot cleanly, use:
```
$ cros_sdk --delete 
```

 * https://github.com/ds-hwang/wiki/wiki/Build-Chromium-for-Chromium-OS-and-Deploy-to-real-device.
 
## Tips
### Entering Developer Mode in Acer C720
 * http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices/acer-c720-chromebook

### Getting to a command prompt
* You can get to VT-2 by pressing: ```[ Ctrl ] [ Alt ] [ => ]``` 
 * the [ => ] key is the right-arrow key just above the number 3 on your keyboard.
* Get back to the browser. Just press: ```[ Ctrl ] [ Alt ] [ <= ]```

### Build a pacakge
```
chroot$ emerge-amd64-generic chromeos-chrome
```
### Root permission 
```
chronos@localhost sudo su
```

### Arch Linux
You can build CrOS in Arch Linux by enabling ozone-gbm as follows:
* Add "target_os = ['android']" to .gclient in the parent directory of ./src
* Install openJDK8 as follows:
```
$ sudo pacman -S jdk8-openjdk
```

```
config("runtime_library") {
  # Set here because OS_CHROMEOS cannot be autodetected in build_config.h like
  # OS_LINUX and the like.
  if (is_chromeos) {
    defines = [ "OS_CHROMEOS" ]
  }

  if ((!is_chromeos || default_toolchain != "//build/toolchain/cros:target") &&
      (!use_custom_libcxx || current_cpu == "mipsel")) {
    libs = [ "atomic" ]
  }
}
```
https://cs.chromium.org/chromium/src/build/config/linux/BUILD.gn