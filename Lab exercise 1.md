# Lab Exercise 1 — Installation of Technologies

**Course:** Full Stack Development

**Aim:** To install, configure and verify the essential technologies required for full stack web application development.

## Technologies used

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime environment |
| npm | Package manager that comes with Node.js |
| Express.js | Backend web application framework |
| Angular | Frontend development framework |
| React | Frontend user interface library |
| MongoDB | NoSQL database |
| MongoDB Shell (mongosh) | Command line client for MongoDB |
| MongoDB Compass | Graphical client for MongoDB |
| VS Code | Source code editor |
| Git | Version control |

## Procedure

### 1. Node.js and npm

1. Download the LTS installer from the official Node.js website and run it.
2. Accept the default options and finish the installation.
3. Open a new terminal and verify both tools:

```
node -v
npm -v
```

The first command prints the Node.js version, the second the npm version. If either command is not found, the terminal was opened before the installation and has to be restarted.

### 2. Express.js

1. Create a project folder and open it in the terminal.
2. Initialise a Node.js project and install Express:

```
mkdir express-demo
cd express-demo
npm init -y
npm install express
```

`npm init -y` creates `package.json` with default values. `npm install express` downloads Express into `node_modules` and records it as a dependency.

### 3. Angular

1. Install the Angular CLI globally:

```
npm install -g @angular/cli
```

2. Create and start an application:

```
ng new angular-app
cd angular-app
ng serve
```

`ng serve` starts a development server on `http://localhost:4200`.

### 4. React

1. Create a React application with Vite:

```
npm create vite@latest react-app -- --template react
cd react-app
npm install
npm run dev
```

`npm run dev` starts the development server, usually on `http://localhost:5173`.

### 5. MongoDB

1. Download MongoDB Community Server and install it, keeping the default service option.
2. Install MongoDB Shell and MongoDB Compass.
3. Start the MongoDB service and verify the connection:

```
mongosh
```

The shell opens and shows the server address and the database it is connected to. `exit` closes it.

### 6. VS Code and Git

1. Install VS Code and open the project folder in it.
2. Verify Git:

```
git --version
```

## Observation

- Node.js and npm installed correctly and both reported their versions.
- Express installed inside the project folder and appeared in `package.json`.
- Angular and React applications were created and both development servers opened in the browser.
- MongoDB service started and `mongosh` connected to it.
- VS Code opened the project folders, and Git reported its version.

## Result

All the required technologies for full stack web application development were installed, configured and verified.

## Learning outcomes

- Setting up a full stack development environment on one machine.
- Managing project dependencies with npm.
- Creating and running a frontend project with Angular and with React.
- Understanding the role of the backend framework and the database in the stack.
- Using a code editor and version control in daily work.
