Visual Studio is not needed at all. You do not even need it for Windows. It is part of the "minimal requirements" just to simplify setup and what a developer has to install.
CMake generates "build scripts" for different toolchains. In Windows, the "chosen path" is MSBuild + MSVC toolchain. MSBuild can be installed as a standalone tool and so does MSVC toolchain (is known as "Visual Studio Build Tools" and also installs MSBuild). Our CI servers do not use Visual Studio for example, they use Visual Studio Build Tools.
You can also generate "build scripts" for Ninja and choose the MSVC toolchain or Clang. We only have toolchain configuration for MSVC and Clang (not gcc). For generators, you can generate whatever options cmake has: https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html
If you want to setup a different toolchain, you can: https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html
Thats how we setup Android and iOS.
Now the "fine print": supporting and making sure all generators and all toolchains for all platforms are working all the times is expensive. Despite we avoid writing specific things for a generator, we found that not all generators support everything and CMake does a better job in some generators vs others. So, we choose a "golden path" for each platform:
- Windows: MSBuild + MSVC, currently VS 2019
- Linux: Ubuntu 18 + Ninja + Clang 9 (being updated to Ubuntu 20, Clang 12)
- Mac: Big Sur + XCode 11.5 (and only x86, although cross-compiling from M1 to x86 and running works)
- iOS: same as Mac, targets iOS 13, but that can be modified through LY_IOS_DEPLOYMENT_TARGET
- Android:  arm64-v8a, API: 21, NDK r21d, Ninja, Gradle wrapper, Clang
Options outside of that "golden path" are "at your own risk", we encourage them, but we cannot "promise" they will be working, simply because CI does not validate them.