### 1. What to do if PSK Node not responding to requests made from browser or any client?
<img src="assets/tutorials/how_to_web/image4.png" alt="PSK Node not responding" width="400">

Make sure that **npm run start** command in running and that there were no build errors that are preventing obtaining the source code of PSK ready.

**Recommendation**: If the issue persist try to stop all node processes and start again the PSK node by running the **npm run start** command.


***

## 2. What to do if running npm run start or npm run watch command “Unexpected string in JSON at position ” message is displayed?

Open and check the content of **build/build.json** file is JSON complaint and parsable. If it is JSON complaint then check again the code in the last file that you edited before trying to start the PSK Node.

**Recommendation**: To build the PSK source code without getting up the PSK Node process just run **npm run runtime** command. This command will try to build the PSK source code.

***

### 3. What to do if after a SWARM is started but no result is received even if the SWARM execution "finished"?

Check where the call of **this.return()** function is made in your SWARM definition and check if is a reachable code.