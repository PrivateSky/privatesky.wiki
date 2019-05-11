# Prerequisites
Install or update **Node** and Npm to version **10.15.3** or newer.

# Install and start a PSK Node
First of all, create a local clone of the PrivateSky Github project:
```
git clone https://github.com/PrivateSky/privatesky
```
Enter into checkout folder and run the following command:
```
cd privatesky
npm run install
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