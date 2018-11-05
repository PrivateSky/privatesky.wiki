# Prerequisites
Install or update **Node** and Npm to version **6.4.0** or newer.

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
The Node version is checked and if all is good, the installation process begins by downloading required dependencies. Once the installation process has finished successfully, the following command needs to be run:
```
npm run start
```
At this point, our PrivateSky installation is done and our PrivateSky Node is up and ready to go!

During development instead of the npm run start command, run 
```
npm run watch
```
**Note:** The difference is that during development PSK Node code is necessary to be rebuilt every time that source code and folders are modified according to the project's needs.

# How to extend PSK Node functionality
Extending PSK Node functionality means to add new SWARM definitions that model new business workflows. Adding new SWARM definitions is really easy, all we need to do is to create or update a file with the business logic that is desired.
Suppose that the PSK Node needs an Echo swarm capable to show that the system is up and running and everything goes according to plan.

1. Navigate to the directory that holds the PSK Node source code and identify the folder libraries

<img src="assets/tutorials/how_to_web/image2.png" alt="libraries folder" width="400">

2. Open folder libraries and create a new folder called _**example**_
<img src="assets/tutorials/how_to_web/image3.png" alt="example folder" width="400">

3. In the new folder create a file called _**index.js**_
<img src="assets/tutorials/how_to_web/image1.png" alt="index file of example folder" width="400">

4. Open the file _**index.js**_ and paste the following code
```javascript
$$.swarms.describe("Echo", {
	say:function(message){
		this.return("Echo is saying: " + message);
	}
});
```
After pasting the above code **save** and _exit_ file.

**Note**: Basically we describe a swarm called **"Echo"** that has a phase called **"say"**. The phase takes an argument **"message"** that is concatenated with the string "Echo is saying: " and returned back to the client.


5. Navigate to **privatesky/builds** and edit the file **build.json**
<img src="assets/tutorials/how_to_web/image8.png" alt="build.json file" width="400">
 
6. Open the file **build.json** and edit according to next picture
<img src="assets/tutorials/how_to_web/image6.png" alt="content of build.json file" width="400">

7. Create a folder called **web** in the **PrivateSky** root folder
<img src="assets/tutorials/how_to_web/image5.png" alt="new web folder" width="400">

8. Into web folder create a file called index.html
<img src="assets/tutorials/how_to_web/image7.png" alt="new index.html file into web folder" width="400">

9. Open and paste into index.html the following code

```html
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <title>PSK web</title>
   <script src="../builds/devel/webruntime.js"></script>
   <script src="../builds/devel/pskruntime.js"></script>
</head>
<body>
<script>
   require("callflow");
   const ris = require('interact').createRemoteInteractionSpace('testRemote', 'http://127.0.0.1:8080', 'localhost/agent/system');

   ris.startSwarm('Echo', 'say', "hello world!").onReturn(function(info) {
       console.log(`Returning message "${info}"` );
   });

</script>
</body>
</html>
```
**Note**: In few words all we do in client application is to start the swarm called "Echo" with the phase name "say" and the argument "hello world!". And in order to receive our swarm result from the PSK Node we call the onReturn function passing a handler function.

10. Make sure that the command npm run watch is still running

11. Now run the index.html file in a browser and check console
<img src="assets/tutorials/how_to_web/image9.png" alt="the result of running a swarm in browser" width="400">

# Angular
In order to start a SWARM from an Angular App, there are few steps that need to be done.

1. Add the **webruntime.js** and **pskruntime.js** files into the **angular.json** file
```javascript
"styles": [
    "styles.css"
],
"scripts": ["path_to_file/webruntime.js", "path_to_file/pskruntime.js"],
```
By skipping this step the Angular App will not be able to load the files.

2. Into the *.ts file that you want to start a SWARM you need to annotate the lines with @ts-ignore for the moment.
```javascript
    // @ts-ignore
    require("callflow");
    // @ts-ignore
    const ris = require('interact').createRemoteInteractionSpace('testRemote', 'http://127.0.0.1:8080', 'localhost/agent/system');

    ris.startSwarm('Echo', 'say', "hello world!").onReturn(function(info) {
        console.log(`Returning message "${info}"` );
    });
``` 


# F.A.Q.
For frequently asked questions and answers please check [F.A.Q page](https://github.com/PrivateSky/privatesky/wiki/F.A.Q.)


