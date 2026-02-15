# Requirements Document: Saf(H)er — Safest Over Shortest

## Introduction

Saf(H)er is a women-safety navigation web prototype that prioritizes safety over distance. The system recommends the safest route between two locations by analyzing safety metrics including CCTV coverage, crowd presence, and traffic conditions. This prototype demonstrates a safety-first approach to navigation, providing users with visual indicators and emergency features to enhance personal security during travel.

## Project Overview

Saf(H)er addresses the critical need for safety-conscious navigation by calculating and displaying routes based on comprehensive safety scores rather than shortest distance. The system uses mock data to simulate real-world safety indicators, providing users with actionable information through an intuitive map-based interface.

## Glossary

- **System**: The Saf(H)er navigation web application
- **User**: A person using the Saf(H)er application to plan safe routes
- **Safety_Score**: A numerical value (0-100) representing the overall safety of a route segment
- **CCTV_Coverage**: The presence and density of surveillance cameras along a route
- **Crowd_Indicator**: A metric representing the number of people present in an area
- **Traffic_Score**: A metric representing vehicle traffic density and flow
- **Route**: A path between start and destination locations displayed on the map
- **SOS_Button**: An emergency feature that displays emergency contact information
- **Map_Module**: The component responsible for rendering the interactive map
- **Safety_Engine**: The component that calculates safety scores
- **Emergency_Module**: The component handling SOS functionality
- **Visualization_Layer**: The component displaying legends, icons, and safety indicators
- **Mock_Data**: Simulated data representing real-world safety metrics for prototype purposes

## Constraints

- The System SHALL be implemented as a prototype only
- The System SHALL use mock data for all safety metrics
- The System SHALL NOT require real-time API integration
- The System SHALL NOT require backend server infrastructure
- The System SHALL operate as a frontend-only application

## Assumptions

- Users will grant location access permissions when requested
- Mock data accurately represents real-world safety patterns
- Users have internet connectivity for loading map tiles
- Users access the application through modern web browsers
- The prototype demonstrates feasibility for future production implementation

## Requirements

### Requirement 1: Map Display and Interaction

**User Story:** As a user, I want to view an interactive map, so that I can visualize my location and plan routes.

#### Acceptance Criteria

1. WHEN the application loads, THE Map_Module SHALL display an interactive map using Leaflet and OpenStreetMap tiles
2. WHEN a user interacts with the map, THE Map_Module SHALL support pan and zoom operations
3. THE Map_Module SHALL render map tiles within 2 seconds of initial page load
4. WHEN the map is displayed, THE System SHALL center the map on a default location or user's current location if available

### Requirement 2: Location Marking

**User Story:** As a user, I want to set start and destination points, so that I can define my journey.

#### Acceptance Criteria

1. WHEN a user clicks on the map, THE System SHALL place a start marker at the clicked location
2. WHEN a user clicks on the map after placing a start marker, THE System SHALL place a destination marker at the clicked location
3. WHEN both markers are placed, THE System SHALL display distinct visual indicators for start and destination markers
4. WHEN a user wants to change markers, THE System SHALL allow removal and replacement of existing markers

### Requirement 3: Route Visualization

**User Story:** As a user, I want to see the recommended safe route, so that I can follow it during my journey.

#### Acceptance Criteria

1. WHEN start and destination markers are placed, THE System SHALL calculate and display a route between them
2. WHEN displaying a route, THE Visualization_Layer SHALL render the route as a polyline on the map
3. WHEN a route is displayed, THE Visualization_Layer SHALL color-code the route based on safety levels
4. THE System SHALL display the route within 1 second of both markers being placed

### Requirement 4: Safety Score Calculation

**User Story:** As a user, I want to know the safety level of my route, so that I can make informed decisions about my travel.

#### Acceptance Criteria

1. WHEN a route is calculated, THE Safety_Engine SHALL compute a Safety_Score based on CCTV_Coverage, Crowd_Indicator, and Traffic_Score
2. THE Safety_Engine SHALL assign weights to each safety metric in the calculation
3. WHEN calculating Safety_Score, THE Safety_Engine SHALL produce a value between 0 and 100
4. WHEN a Safety_Score is calculated, THE System SHALL display the score prominently to the user
5. THE Safety_Engine SHALL prioritize routes with higher Safety_Score values

### Requirement 5: CCTV Coverage Display

**User Story:** As a user, I want to see CCTV camera locations, so that I can understand surveillance coverage along my route.

#### Acceptance Criteria

1. WHEN the map is displayed, THE Visualization_Layer SHALL show CCTV camera markers at their coordinates
2. THE System SHALL distinguish between confirmed CCTV cameras and expected CCTV locations using different marker styles
3. WHEN a user hovers over a CCTV marker, THE System SHALL display additional information about the camera
4. THE Visualization_Layer SHALL use distinct icons for confirmed and expected CCTV cameras

### Requirement 6: Emergency SOS Feature

**User Story:** As a user, I want quick access to emergency contacts, so that I can get help if I feel unsafe.

#### Acceptance Criteria

1. THE System SHALL display an SOS_Button prominently on the interface at all times
2. WHEN a user clicks the SOS_Button, THE Emergency_Module SHALL display emergency contact information
3. WHEN the SOS panel is displayed, THE Emergency_Module SHALL show local emergency numbers and helpline contacts
4. WHEN a user wants to close the SOS panel, THE System SHALL provide a clear close mechanism

### Requirement 7: Crowd Presence Indicator

**User Story:** As a user, I want to know about crowd density along my route, so that I can choose well-populated areas for safety.

#### Acceptance Criteria

1. WHEN a route is displayed, THE System SHALL show Crowd_Indicator values for route segments
2. THE Visualization_Layer SHALL use visual indicators to represent crowd density levels
3. WHEN calculating Safety_Score, THE Safety_Engine SHALL factor in higher crowd density as a positive safety indicator
4. THE System SHALL display crowd information in a way that does not clutter the map interface

### Requirement 8: Traffic Score Display

**User Story:** As a user, I want to understand traffic conditions, so that I can assess both safety and travel time.

#### Acceptance Criteria

1. WHEN a route is displayed, THE System SHALL show Traffic_Score information for the route
2. THE Visualization_Layer SHALL display traffic levels using color coding or numerical indicators
3. WHEN calculating Safety_Score, THE Safety_Engine SHALL consider moderate traffic as a positive safety factor
4. THE System SHALL update traffic display when route changes occur

### Requirement 9: Legend and Information Panel

**User Story:** As a user, I want to understand the meaning of map symbols, so that I can interpret the safety information correctly.

#### Acceptance Criteria

1. THE System SHALL display a legend panel explaining all map symbols and color codes
2. WHEN the legend is displayed, THE Visualization_Layer SHALL show meanings for CCTV markers, safety colors, and crowd indicators
3. THE System SHALL allow users to toggle the legend panel visibility
4. THE legend SHALL remain accessible throughout the user session

### Requirement 10: Responsive User Interface

**User Story:** As a user, I want the application to work on different devices, so that I can access it from my phone or computer.

#### Acceptance Criteria

1. WHEN accessed from different devices, THE System SHALL adapt the layout to screen size
2. THE System SHALL maintain functionality on mobile devices with touch interfaces
3. WHEN the viewport size changes, THE System SHALL reflow interface elements appropriately
4. THE System SHALL ensure all interactive elements are accessible on touch screens

### Requirement 11: Performance and Loading

**User Story:** As a user, I want the application to load quickly, so that I can use it without delays in urgent situations.

#### Acceptance Criteria

1. THE System SHALL load the initial interface within 3 seconds on standard broadband connections
2. WHEN performing route calculations, THE System SHALL complete calculations within 1 second
3. THE System SHALL minimize external dependencies to reduce loading time
4. WHEN loading map tiles, THE System SHALL display a loading indicator to provide feedback

### Requirement 12: Visual Clarity and Usability

**User Story:** As a user, I want clear visual indicators, so that I can quickly understand safety information without confusion.

#### Acceptance Criteria

1. THE Visualization_Layer SHALL use intuitive color schemes for safety levels (green for safe, yellow for moderate, red for unsafe)
2. THE System SHALL provide sufficient contrast between map elements for readability
3. WHEN displaying multiple information layers, THE System SHALL maintain visual hierarchy and clarity
4. THE System SHALL use standard iconography that is easily recognizable

### Requirement 13: Data Management

**User Story:** As a developer, I want well-structured mock data, so that the prototype accurately simulates real-world scenarios.

#### Acceptance Criteria

1. THE System SHALL use Mock_Data structures for CCTV coordinates, route paths, and safety metrics
2. THE Mock_Data SHALL represent realistic geographic coordinates and safety values
3. WHEN Mock_Data is loaded, THE System SHALL validate data structure integrity
4. THE System SHALL organize Mock_Data in a format that facilitates future API integration
