# Prerequisites
Install or update **Node** and Npm to version **6.4.0** or newer.

# Install and start a PSK Node
First of all clone locally PrivateSky Github project:
```
git clone https://github.com/PrivateSky/privatesky
```
Enter into checkout folder and run the following command:
```
cd privatesky
npm install
```
First of all the Node version is checked and if all good installation process begins by downloading required dependencies. Once the installation process is finished with success the following command need to be run:
```
npm run start
```
At this point in time our PrivateSky installation is done and our PrivateSky Node is up and ready to go!

During development instead of the npm run start command run 
```
npm run watch
```
**Note:** The difference is that during development PSK Node code is necessary to be rebuilt every time that source code and folders are modified according to the project needs.