# Understanding Project Management in NodeJS

## a. Package Managers

### What is a package manager?
A package manager is a tool that helps us download and use ready-made code written by other developers.  
This code is called a package or library.

Example:  
If we want to use Express in our project, the package manager installs it for us.

### Why do we need package managers in backend development?
In backend development, we use many libraries to save time.  
Package managers help us:
- Install libraries easily
- Keep track of used libraries
- Use the same setup on different systems

### Problems faced if package managers are not used
- We have to manually copy libraries
- Project setup becomes difficult
- Different systems may use different versions
- Team members may face errors


## b. NPM (Node Package Manager)

### What is NPM?
NPM is the package manager that comes with Node.js.  
It is used to install and manage packages for Node.js projects.

### Why is NPM important for Node.js applications?
NPM is important because it:
- Installs required packages
- Manages package versions
- Helps run project commands

### How NPM helps in managing dependencies
When we install a package using NPM:
- The package name is saved in `package.json`
- The package files go into `node_modules`
- The exact version is saved in `package-lock.json`

Example command:
```bash
npm install express

## c. Backend Project Initialization

### What is the command used to initialize a backend (Node.js) project?
We use the following command to start a new Node.js project:

npm init

### What do npm init and npm init -y do?
- `npm init`  
  This command asks some simple questions like project name and version.  
  After that, it creates a file called `package.json`.

- `npm init -y`  
  This command skips all questions.  
  It creates the `package.json` file with default values.


## d. Files and Folders Created After Project Initialization

### package.json
- This is the main file of the project
- It keeps project details
- It stores the list of packages used in the project
- It is very important for the project

### node_modules
- This folder stores all installed packages
- It is created automatically
- It is very large in size

### package-lock.json
- This file saves the exact package versions
- It helps the project run the same on every system
- It avoids version problems

### Which files or folders should not be pushed to GitHub and why?
- `node_modules`  
  Reason: It is very large and can be created again using `npm install`

### Which files must be pushed to GitHub and why?
- `package.json` – tells which packages are used
- `package-lock.json` – keeps package versions same
- `answer.md` – contains the assignment answers
