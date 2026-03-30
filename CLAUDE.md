# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SwellVis is a real-time 3D visualization of directional ocean swell data for Wollongong, Australia. The application fetches live data from the Open-Meteo Marine API and creates interactive cymatic patterns that respond to swell height, period, and direction. When live data is unavailable, it falls back to a sophisticated simulation.

## Architecture

- **Single-file application**: All code is contained in HTML files with embedded CSS and JavaScript
- **Main class**: `DirectionalOceanCymatic` encapsulates all application logic
- **State management**: Application state is managed in `this.state` object
- **Configuration**: Static settings stored in `this.config` object
- **Data flow**: API data → timeline processing → visual updates → Three.js rendering

## Key Components

### Core Systems
- **Cymatic ring generation**: Creates directional wave patterns based on swell data
- **Timeline system**: Manages historical, current, and forecast swell data
- **Interactive UI**: Analysis panel with real-time controls and data display
- **3D rendering**: Three.js scene with post-processing effects (bloom, FXAA)

### Data Processing
- **API integration**: Fetches from Open-Meteo Marine API for Wollongong coordinates
- **Simulation fallback**: Generates realistic swell patterns when API unavailable  
- **Directional calculations**: Converts swell direction to visual emphasis patterns
- **Timeline interpolation**: Smooth transitions between data points

## Development Workflow

### Running the Application
- Open any `.html` file directly in a web browser
- No build process or dependencies required
- Latest version is typically `directional_ocean_cymaticv4.html`

### Key Files
- `directional_ocean_cymaticv*.html`: Main application versions
- `gemini.md`: Project documentation for Gemini agent (contains useful context)

### Making Changes
- Modify HTML, CSS, and JavaScript directly in the HTML file
- Test changes by refreshing browser
- Use developer tools for debugging Three.js rendering and API calls

## Technical Details

### Three.js Setup
- Uses Three.js r128 with post-processing composer
- Camera positioned at (30, -63.5, 135.9) for optimal viewing angle
- Bloom and FXAA passes for visual enhancement

### API Configuration
- Coordinates: Wollongong (-34.425, 150.893)
- Fetches hourly data for past 1 day + forecast 2 days
- Parameters: swell_wave_height, swell_wave_period, swell_wave_direction

### Performance Considerations
- Maximum 80 rings in scene at once
- Dynamic ring creation based on swell amplitude
- Geometry disposal on ring removal to prevent memory leaks
- Responsive design with mobile-optimized controls