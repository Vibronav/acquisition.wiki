This page details the structure and functionality of the front-end application built with React and Vite.

## Front-app Structure 

The project follows a common React application structure, with the following key directories:

`themes.js`: This file defines the light and dark theme styles for the application.
`index.css`: This file contains global CSS styles applied throughout the app.
`components`: This directory houses reusable UI components like WebcamRenderer, CheckList, MaterialsAndSpeeds, etc.
`pages`: This directory stores components representing specific views, such as Acquisition and ConfigChange.
`main.jsx`: This file might be used for initial setup or configuration (although not shown in the provided code).
`App.jsx`: The main application entry point.

## App.jsx

**JSX Structure:** The code leverages JSX syntax to define the application's UI structure:
- `NavBar` component handles navigation, theme switching, and toggling the configuration page display.
- A container component wraps either the `ConfigChange` or `Acquisition` page based on the configChange state. This enables switching between configuration and acquisition modes.
- It utilizes `ThemeProvider` from `@mui/material` to apply the appropriate theme (light or dark) based on the light state.
- `CssBaseline` ensures consistent baseline styles throughout the app.

`@mui/material` is used in the application offering precoded styling of the components, interactions, icons and more.

**State Management:** It uses React's `useState` hook to manage various application states:
- `configChange (boolean)`: Controls whether the configuration page is displayed (configuration of username, materials, speeds etc.).
- `light (boolean)`: Tracks the currently active theme (light or dark).
- `config (object)`: Holds configuration details like username, connection information, default and chosen materials/speeds, and local/remote directory paths.

**Theme Toggle Function:** The toggleTheme function is responsible for switching between light and dark themes based on the current state.

### See Pages and `Components` in this wiki for detailed documentation. 


