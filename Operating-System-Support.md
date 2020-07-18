Luna Purpura aims to be highly portable software. However, because the
project is still in its early stages, we don't have very many resources to
ensure everything works on all the platforms we do plan on supporting.

@dressupgeekout's primary development environment is Mac OS X.

# Support Chart

## Critical platforms

Luna Purpura is intended to run without issue on these platforms.

| OS               | Can build?      | Caveats?             | 
| ---              | ---             | ---                  |
| Linux            | YES             | Debian only so far   |
| Mac OS X         | YES             |                      | 
| Windows          | YES             | No PNG support yet   |


## Less critical platforms

These platforms are less important, but of course, support is always
welcome.


| OS       | Can build? |
| ---      | ---        |
| NetBSD   | YES        |



# Building on Windows

## Building with Visual Studio 2019

Here's what I had to do in order to build Luna Purpura on Windows 10.

- Get Visual Studio
- Make sure it has the capability to build desktop apps in C++ with CMake.
  (Microsoft calls this feature "C++" but they really mean C/C++.) 
- Clone Luna Purpura from GitHub and make sure you've checked out the latest
  code in the 'master' branch. Windows support wasn't present in Luna
  Purpura _at all_ until July 5, 2020.
- You have the option to change the CMake parameters. For the time being,
  you must disable support for Lua, mruby and PNG.
- Now you should be able to Ctrl-Shift-B to build!


## Crosscompiling with mingw

After giving a shot, maybe we'll upload some precompiled binaries 