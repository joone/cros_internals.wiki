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
gclient sync --with_branch_heads --with_tags
```
https://www.chromium.org/developers/how-tos/get-the-code/working-with-release-branches



## CrOS build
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