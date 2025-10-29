# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [1.0.5] - 2025-10-29

- FIXED: Add null-check for getContainer() in _updateClip method to prevent errors during map interactions

## [1.0.4] - 2025-10-29

- FIXED: Properly dispose layer containers when removing control to prevent memory leaks
- FIXED: Add null-check for getContainer() to handle cases where layers are already removed

## [leaflet-splitmap]

- ADDED: Allows Leaflet version 0.7.7 through 1.x

## [leaflet-side-by-side v2.0.0] - 2015-12-08

- ADDED: Add `setLeftLayers()` and `setRightLayers()` methods
- ADDED: `options.padding`
- ADDED: `getPosition()` returns the x coordinate (relative to the map container) of the divider
- FIXED: **[BREAKING]** Export factory function on `L.control` not `L.Control`
- FIXED: Slider drag was not working on touch devices

## [leaflet-side-by-side v1.1.1] - 2015-12-03

- FIXED: fix package.json settings for npm distribution

## [leaflet-side-by-side v1.1.0] - 2015-12-03

- ADDED: Events
- FIXED: Fix initial divider position in Firefox, should start in middle of map

## [leaflet-side-by-side] v1.0.2 - 2015-12-02

Initial release
