### Node.js
- [ ] 1\.Node js is neither a framework os a programming language. It is a Javascript runtime environment that allows javascript to run outside the browser.
- [ ] 2\.V8 is a javascript engine that is used by node js to be very performant.
- [ ] 3\. Nom-blocking I.O means Node.js can continue handling others tasks while waiting for an operation like reading a file to finish. One Node.js can handle thousands of requests because it doesn't wait for one request to finish before handling another.It can keep accepting requests while waiting for operations to complete.

### Node.js and the browser
- [ ] 4\.In the browser, we can use document and window to interact with the webpage while in Node.js, we can use the fs module to access files and the process object to interact with the running process.
- [ ] 5\.In Node.js, developers can control the environment and choose which version they want to use. But in the browser, they cannot choose which browser their visitors will use, so some visitors might have browsers that don't support the newest JavaScript features.

### npm
- [ ] 6\.`npm install` installs all the packages listed in the package.json file that the project needs. These packages are stored in the `node_modules` folder.
- [ ] 7\.`dependencies` contains packages needed to run the app, while `devDependencies` contains tools used during development.For dependencies, we use `npm install package-name` and for devDependencies we use `npm install package-name --save-dev`.
- [ ] 8\.npm is the standard package manager for Node.js. An npm script is a command defined in package.json to run a task.For example ` "scripts":{ "dev": "node server.js"}` and we can run it by using `npm run dev`.
- [ ] 9\. `^1.4.2` allows minor and patch updates while `~1.4.2` only allows patch updates.
- [ ] 10\.`package-lock.json` records the exact versions of installed packages.It should be committed to GitHub but `node_modules` should not.

### CommonJS and ES Modules
- [ ] 11\.In `CommonJS` export: module.exports=myFunction, import: myFunction=require('./myFile') and in `ESM` export: export default myFunction , import:import myFunction from './myFile.js'
- [ ] 12\.To make node.js treat a file as an ES Module, we can add "type": "module" in package.json or use .mjs file extension.
- [ ] 13\.CommonJS loads modules synchronously,while ESM loads them asynchronously.Another difference is that ESM supports tree shaking and CommonJS does not.
- [ ] 14\.In a new project, we should use ESM because it is the modern Javascript standars and works in both Node.js and browsers.