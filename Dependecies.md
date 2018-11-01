PrivateSky project has a dedicated script that handles all dependencies management (install, update etc.)<br>
The script that handles PrivateSky deps is found in **bin/scripts/build-devel.js**. <br>
<img src="assets/tutorials/deps/image1.png" alt="build-devel.js file" width="400"><br>
The role of **build-devel.js** file is to run a specific deps configuration when somebody needs to install or update a PrivateSky installation dependecies.<br>

***

**Note**: PrivateSky project tries to avoid using NPM packages and NPM in general (or any other build system) for the dependencies for the core of the project and that is why we have a custom script that helps with the deps.

***

To add a new dependency in a PrivateSky installation just modify the config JSON object present in build-devel.js accordingly.<br><br>
If you need to add a **dependency from npm** just add something like this in the JSON:
```javascript
{
    "name": "name_of_npm_dependency",
    "src": "npm",
    "actions": ["install"]
}
```
If you need to add a **dependency from github** just add something like this in the JSON:
```javascript
{
    "name": "name_of_github_dependecy",
    "src": "https://github.com/name_of_organization_or_github_user/name_of_github_dependecy.git"
}
```
Once a dependency is added run **npm install** or **npm run update** command according to project status.