# Building & Installing
# Building from Source
ExtPlane-Panel uses the Qt Framework for graphics and cross-platform compatibility. Before building you'll need to setup Qt 4.5 or greater to compile ExtPlane-Panel.

The requirements for ExtPlane-Panel are as follows:

* C++ Toolchain
* XPlane SDK
* Qt Framework 4.5+
* ExtPlane

## Linux
### Ubuntu 12.04 LTS
```bash
# 1: Install required libraries and tools
sudo apt-get install git build-essential libqt4-dev qtmobility-dev

# 2: Download source code from GitHub
git clone https://github.com/dankrusi/XPlaneSDK.git #TODO: not required for Panel
git clone https://github.com/vranki/ExtPlane.git
git clone https://github.com/vranki/ExtPlane-Panel.git

# 3: Build project
cd ExtPlane-Panel
qmake
make
```