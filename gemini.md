This file contains project-specific information and instructions for the Gemini agent.

## Project Overview

The project is a real-time, 3D visualization of directional ocean swell data for Wollongong, Australia. It uses the Open-Meteo Marine API to fetch live and forecast data, and falls back to a sophisticated simulation if the API is unavailable. The visualization is built with Three.js and features an interactive timeline, detailed analysis panel, and dynamic cymatic patterns that respond to swell height, period, and direction.

## Key Technologies

*   **Frontend:** HTML5, CSS3, JavaScript (ES6+)
*   **3D Graphics:** Three.js (r128)
*   **Data Source:** Open-Meteo Marine API

## Project Conventions

*   **Architecture:** The application is self-contained within a single HTML file. All JavaScript logic is encapsulated in the `DirectionalOceanCymatic` class.
*   **State Management:** Application state is managed within the `this.state` object inside the main class.
*   **Configuration:** Static configuration is stored in the `this.config` object.
*   **Styling:** CSS is embedded in the `<style>` tag and uses modern features like CSS Grid, Flexbox, and custom properties for a responsive layout.
*   **Asynchronous Operations:** `async/await` is used for fetching data from the API.

## Important Commands

(No build or package management commands are required. The project can be run by opening the HTML file in a web browser.)