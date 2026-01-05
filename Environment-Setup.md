# React Environment Setup

Before starting development with React, you need to set up the proper environment on your system. This includes installing Node.js, creating a React application, and understanding the project structure.

---

## Installing Node.js and npm

React requires **Node.js** to run development tools and **npm** (Node Package Manager) to manage dependencies.

### What are Node.js and npm?
- **Node.js**: A JavaScript runtime that allows JavaScript to run outside the browser
- **npm**: A package manager that comes bundled with Node.js

### Installation Steps
1. Go to the official Node.js website
2. Download the **LTS (Long Term Support)** version
3. Install Node.js (npm is installed automatically)

### Verify Installation
After installation, check versions using:
```bash
node -v
npm -v
```

If version numbers appear, Node.js and npm are installed correctly.

---

## Creating a React App Using Vite

**Vite** is a modern build tool that provides a faster and simpler development experience compared to traditional setups.

### Why Vite?
- Very fast development server
- Instant hot module replacement (HMR)
- Lightweight and modern
- Recommended for new React projects

### Create a React App with Vite
Run the following command in your terminal:
```bash
npm create vite@latest my-react-app
```

Then follow the prompts:
- Select **React** as the framework
- Choose **JavaScript** or **TypeScript**

Navigate to the project folder and install dependencies:
```bash
cd my-react-app
npm install
```

Start the development server:
```bash
npm run dev
```

Your React app will now be running locally.

---

## Understanding the Project Folder Structure

After creating a React app with Vite, you will see a folder structure similar to this:

```
my-react-app/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

### Important Folders & Files

#### `node_modules/`
- Contains all installed dependencies
- Automatically managed by npm

#### `public/`
- Static assets like images and icons

#### `src/`
- Main application source code
- Components, styles, and logic live here

#### `App.jsx`
- Root React component

#### `main.jsx`
- Entry point of the React application
- Renders the App component

#### `index.html`
- Single HTML file used in SPA

#### `package.json`
- Project metadata
- Scripts and dependencies
