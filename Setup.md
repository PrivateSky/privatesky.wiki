# Prerequisites
1. Install or update **Node** and Npm to version **12.14.0** or newer.

2. Install **Python 2.7** if it is not currently installed. (https://www.python.org/downloads/release/python-2716/)

3. Install a C/C++ toolchain, like GCC, with support for C++14 minimum. (Instructions bellow)

#### On Windows
Run **as administrator** the following command
```
npm install --global --production windows-build-tools
```

#### On CentOS
```
sudo yum install centos-release-scl-rh
sudo yum --enablerepo=centos-sclo-rh-testing install devtoolset-7-gcc*
echo "source scl_source enable devtoolset-7" >> ~/.bashrc
source ~/.bashrc
```

#### On MacOS

Install Xcode.
You also need to install the Command Line Tools via Xcode. You can find this under the menu Xcode -> Preferences -> Locations (or by running xcode-select --install in your Terminal) 

4. Install node-gyp by following the instruction here: https://github.com/nodejs/node-gyp

# Install and start a PSK Node
First of all, create a local clone of the PrivateSky Github project:
```
git clone https://github.com/PrivateSky/privatesky
```
Enter into checkout folder and run the following command:
```
cd privatesky
npm install
```
The Node version is checked and if is all good the installation process begins by downloading the required dependencies. Once the installation process has finished successfully, the following command needs to be run:
```
npm run start
```
At this point, the PrivateSky installation is done and the PrivateSky Node is up and ready to go!

During development, instead of the npm run start command run 
```
npm run watch
```
**Note:** The difference is that during development PSK Node code is necessary to be rebuilt every time that source code and folders are modified according to the project's needs.

To update an existing PrivateSky installation run command:
```
npm run update
```