## Overview

Our frontend is built upon React and designed using [Figma](https://www.figma.com/design/OLr2cqmmbn0S174TZGi6bX/Coddle.me?node-id=0-1&p=f). It primarily serves to connect users to fishing spots in their local area. While also providing information about the fish species they can encounter and what lures work best for those fish.

## Technology Stack

### Core Framework

The app's frontend is built using the frontend framework: [React](https://react.dev/). React allows frontend developers to build their UI using "individual pieces called components" in order to fully utilize repeatability in JavaScript.

### Backend API Integration

The backend API is built using Python Flask. This backend manipulates and feeds the data to the React Application where users can interact and request new information.

## Libraries and Frameworks

### React Router

The application is a single-page application (SPA), meaning the initial `index.html` is dynamically populated with data from the web server, without needing to load new pages. To accomplish this—[React-Router](https://reactrouter.com/), a multi-strategy router—is used. With this app making use of the lightweight [Declarative Mode](https://reactrouter.com/start/declarative/installation).

### Bootstrap and React Bootstrap

The application uses [Bootstrap](https://getbootstrap.com/) and the [React-Bootstrap](https://react-bootstrap.netlify.app/) libraries to provide the base styling and design templates. Bootstrap is a CSS framework that's focused on mobile-first, frontend web development. While React-Bootstrap rebuilds the framework around React's components model in order to give more control over the function of each component.

### Leaflet

The Frontend predominantly focuses on fishing spot location data. To facilitate this, the project uses [Leaflet](https://leafletjs.com/), an "open-source JavaScript library for mobile-friendly interactive maps." In order to get Leaflet to work more seamlessly with React, [React Leaflet](https://react-leaflet.js.org/) was used. React Leaflet componentizes Leaflet maps and their properties. Though Leaflet maps are static and cannot be dynamically updated. We decided to use Leaflet due to its ease-of-use and how lightweight the framework.