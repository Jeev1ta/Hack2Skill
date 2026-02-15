# Design Document: Saf(H)er — Safest Over Shortest

## Overview

Saf(H)er is a frontend-only web application that provides safety-first navigation for users. The system uses Leaflet.js for interactive mapping, OpenStreetMap for map tiles, and a custom safety scoring algorithm to recommend the safest route between two points. The application is built with vanilla JavaScript, HTML, and CSS to maintain simplicity and minimize dependencies for this hackathon prototype.

The core innovation is the Safety Engine, which combines multiple safety metrics (CCTV coverage, crowd density, traffic levels) into a unified safety score that guides route selection. Unlike traditional navigation systems that optimize for distance or time, Saf(H)er optimizes for user safety.

## Architecture

### System Architecture

The application follows a modular frontend architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                     User Interface                       │
│  (HTML/CSS - Map Container, Controls, Panels)           │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────┴────────────────────────────────────────┐
│              Application Layer (JavaScript)              │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Map Module   │  │ Safety Engine│  │ Emergency    │ │
│  │              │  │              │  │ Module       │ │
│  │ - Leaflet.js │  │ - Score Calc │  │ - SOS Logic  │ │
│  │ - Markers    │  │ - Route Eval │  │ - Contacts   │ │
│  │ - Polylines  │  │ - Weighting  │  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Visualization Layer                       │  │
│  │  - Legend Rendering                               │  │
│  │  - Icon Management                                │  │
│  │  - Color Coding                                   │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────┴────────────────────────────────────────┐
│                   Data Layer                             │
│  (Mock Data - CCTV locations, Routes, Safety Metrics)   │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

- **HTML5**: Structure and semantic markup
- **CSS3**: Styling, responsive layout, visual indicators
- **JavaScript (ES6+)**: Application logic and interactivity
- **Leaflet.js**: Interactive map rendering and manipulation
- **OpenStreetMap**: Map tile provider (no API key required)

### External Dependencies

- Leaflet.js (v1.9.x) - CDN hosted
- OpenStreetMap tiles - Public tile server

## Components and Interfaces

### Map Module

The Map Module is responsible for all map-related functionality including initialization, marker management, and route rendering.

**Responsibilities:**
- Initialize Leaflet map instance
- Handle user interactions (clicks, pan, zoom)
- Manage start and destination markers
- Render route polylines with color coding
- Display CCTV markers

**Key Functions:**

```javascript
// Initialize the map
function initializeMap(containerId, centerCoords, zoomLevel)
  Input: containerId (string), centerCoords ([lat, lng]), zoomLevel (number)
  Output: Leaflet map instance
  
// Add a marker to the map
function addMarker(map, coords, markerType)
  Input: map (Leaflet instance), coords ([lat, lng]), markerType (string: 'start'|'destination'|'cctv-confirmed'|'cctv-expected')
  Output: Leaflet marker instance
  
// Draw route on map
function drawRoute(map, routeCoords, safetyScore)
  Input: map (Leaflet instance), routeCoords (array of [lat, lng]), safetyScore (number 0-100)
  Output: Leaflet polyline instance with color based on safety score
  
// Clear all markers of a specific type
function clearMarkers(map, markerType)
  Input: map (Leaflet instance), markerType (string)
  Output: void
```

**Interface with Other Modules:**
- Receives safety scores from Safety Engine to color-code routes
- Provides coordinate data to Safety Engine for route calculation
- Triggers Visualization Layer updates when markers are placed

### Safety Engine

The Safety Engine calculates safety scores for routes based on multiple weighted factors.

**Responsibilities:**
- Calculate overall safety score for a route
- Weight and combine CCTV coverage, crowd density, and traffic metrics
- Determine route color coding based on safety thresholds
- Provide safety recommendations

**Safety Score Algorithm:**

```
Safety_Score = (CCTV_Weight × CCTV_Coverage) + 
               (Crowd_Weight × Crowd_Indicator) + 
               (Traffic_Weight × Traffic_Score)

Where:
- CCTV_Weight = 0.4 (40% influence)
- Crowd_Weight = 0.35 (35% influence)
- Traffic_Weight = 0.25 (25% influence)
- All metrics normalized to 0-100 scale
```

**Key Functions:**

```javascript
// Calculate safety score for a route
function calculateSafetyScore(routeSegments)
  Input: routeSegments (array of segment objects with CCTV, crowd, traffic data)
  Output: number (0-100)
  
// Get CCTV coverage for a route segment
function getCCTVCoverage(segmentCoords, cctvLocations)
  Input: segmentCoords ([lat, lng] array), cctvLocations (array of CCTV positions)
  Output: number (0-100) representing coverage density
  
// Get crowd density for a route segment
function getCrowdDensity(segmentCoords, crowdData)
  Input: segmentCoords ([lat, lng] array), crowdData (mock crowd information)
  Output: number (0-100) representing crowd presence
  
// Get traffic score for a route segment
function getTrafficScore(segmentCoords, trafficData)
  Input: segmentCoords ([lat, lng] array), trafficData (mock traffic information)
  Output: number (0-100) representing traffic level
  
// Determine safety level category
function getSafetyLevel(safetyScore)
  Input: safetyScore (number 0-100)
  Output: string ('safe'|'moderate'|'unsafe')
  Thresholds: safe >= 70, moderate 40-69, unsafe < 40
```

**Interface with Other Modules:**
- Receives route coordinates from Map Module
- Provides safety scores to Map Module for visualization
- Supplies safety level data to Visualization Layer

### Emergency Module

The Emergency Module handles SOS functionality and emergency contact display.

**Responsibilities:**
- Display/hide SOS panel
- Show emergency contact information
- Provide quick access to help resources

**Key Functions:**

```javascript
// Toggle SOS panel visibility
function toggleSOSPanel()
  Input: none
  Output: void (shows/hides panel)
  
// Display emergency contacts
function displayEmergencyContacts()
  Input: none
  Output: void (renders contact list in panel)
  
// Format emergency contact information
function formatContactInfo(contactType)
  Input: contactType (string: 'police'|'ambulance'|'helpline')
  Output: formatted contact object with number and description
```

**Emergency Contacts Data Structure:**

```javascript
{
  police: { number: "100", label: "Police Emergency" },
  ambulance: { number: "102", label: "Medical Emergency" },
  womenHelpline: { number: "1091", label: "Women Helpline" },
  nationalEmergency: { number: "112", label: "National Emergency" }
}
```

**Interface with Other Modules:**
- Independent module with minimal coupling
- Triggered by UI button click events

### Visualization Layer

The Visualization Layer manages all visual representations including legends, icons, and color schemes.

**Responsibilities:**
- Render legend panel with symbol explanations
- Manage icon sets for different marker types
- Apply consistent color coding across the application
- Handle legend toggle functionality

**Color Scheme:**

```javascript
Safety Colors:
- Safe (score >= 70): #4CAF50 (green)
- Moderate (score 40-69): #FFC107 (amber)
- Unsafe (score < 40): #F44336 (red)

CCTV Markers:
- Confirmed: Blue camera icon
- Expected: Gray camera icon with dashed border

UI Elements:
- Primary: #6200EA (purple)
- SOS Button: #D32F2F (red)
- Background: #FAFAFA (light gray)
```

**Key Functions:**

```javascript
// Render legend panel
function renderLegend(containerId)
  Input: containerId (string)
  Output: void (creates legend HTML)
  
// Get color for safety score
function getSafetyColor(safetyScore)
  Input: safetyScore (number 0-100)
  Output: hex color string
  
// Get icon for marker type
function getMarkerIcon(markerType)
  Input: markerType (string)
  Output: Leaflet icon object
  
// Toggle legend visibility
function toggleLegend()
  Input: none
  Output: void
```

**Interface with Other Modules:**
- Receives safety scores from Safety Engine
- Provides color values to Map Module for route rendering
- Supplies icons to Map Module for marker creation

## Data Models

### CCTV Location Data

```javascript
{
  id: string,              // Unique identifier
  coordinates: [lat, lng], // Geographic position
  type: string,            // 'confirmed' or 'expected'
  coverage: number         // Coverage radius in meters (for calculations)
}
```

### Route Segment Data

```javascript
{
  coordinates: [[lat, lng], ...], // Array of coordinate pairs
  cctvCoverage: number,           // 0-100 score
  crowdDensity: number,           // 0-100 score
  trafficLevel: number,           // 0-100 score
  safetyScore: number             // Calculated overall score 0-100
}
```

### Mock Data Structure

```javascript
const mockData = {
  cctvLocations: [
    { id: 'cctv1', coordinates: [lat, lng], type: 'confirmed', coverage: 50 },
    // ... more CCTV locations
  ],
  
  routes: {
    'route1': {
      path: [[lat, lng], ...],
      segments: [
        { cctvCoverage: 80, crowdDensity: 70, trafficLevel: 60 },
        // ... more segments
      ]
    }
  },
  
  crowdData: {
    'area1': { density: 75, timeOfDay: 'evening' },
    // ... more crowd data
  },
  
  trafficData: {
    'road1': { level: 65, congestion: 'moderate' },
    // ... more traffic data
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Safety Score Range Invariant

*For any* route segment with CCTV coverage, crowd density, and traffic scores, the calculated safety score must be a number between 0 and 100 inclusive.

**Validates: Requirements 4.3**

### Property 2: Weighted Safety Calculation

*For any* route segment, the safety score calculation must incorporate all three metrics (CCTV coverage, crowd density, traffic level) with their respective weights (0.4, 0.35, 0.25), and the weighted sum must equal the final safety score.

**Validates: Requirements 4.1, 4.2**

### Property 3: Route Color Coding Consistency

*For any* safety score value, the assigned color must consistently match the safety level thresholds: green (#4CAF50) for scores >= 70, amber (#FFC107) for scores 40-69, and red (#F44336) for scores < 40.

**Validates: Requirements 3.3, 12.1**

### Property 4: Marker Type Differentiation

*For any* marker type (start, destination, cctv-confirmed, cctv-expected), each type must receive a distinct visual representation (icon and/or style) that differentiates it from all other marker types.

**Validates: Requirements 2.3, 5.2, 5.4**

### Property 5: Higher Crowd Increases Safety

*For any* two otherwise identical route segments where one has higher crowd density than the other, the segment with higher crowd density must have a higher safety score.

**Validates: Requirements 7.3**

### Property 6: Moderate Traffic Positive Factor

*For any* route segment, when traffic level is in the moderate range (40-70), it must contribute positively to the safety score compared to very low traffic (< 20).

**Validates: Requirements 8.3**

### Property 7: Route Selection Prioritization

*For any* set of multiple calculated routes between the same start and destination, the system must select and display the route with the highest safety score.

**Validates: Requirements 4.5**

### Property 8: CCTV Marker Display Completeness

*For any* set of CCTV location data provided to the system, all CCTV locations must be rendered as markers on the map with appropriate type-specific styling.

**Validates: Requirements 5.1, 5.2**

### Property 9: Crowd Indicator Display

*For any* route with associated crowd density data, the visualization layer must display crowd indicators for all route segments that have crowd data.

**Validates: Requirements 7.1, 7.2**

### Property 10: Traffic Information Display

*For any* route with associated traffic data, the system must display traffic level information using either color coding or numerical indicators for all route segments.

**Validates: Requirements 8.1, 8.2**

### Property 11: Responsive Layout Adaptation

*For any* viewport width change that crosses responsive breakpoints (e.g., mobile < 768px, tablet 768-1024px, desktop > 1024px), the layout must adapt by reflowing interface elements to fit the new screen size.

**Validates: Requirements 10.1**

### Property 12: Mock Data Validation

*For any* mock data loaded into the system, all geographic coordinates must be valid latitude/longitude pairs (lat: -90 to 90, lng: -180 to 180) and all safety metric values must be in the range 0-100.

**Validates: Requirements 13.2, 13.3**

### Property 13: Color Contrast Accessibility

*For any* pair of foreground and background colors used in the interface, the contrast ratio must meet WCAG AA standards (minimum 4.5:1 for normal text, 3:1 for large text).

**Validates: Requirements 12.2**

## Error Handling

### Input Validation Errors

**Invalid Coordinates:**
- When coordinates are outside valid ranges (lat: -90 to 90, lng: -180 to 180), display error message: "Invalid location selected. Please choose a location on the map."
- Prevent marker placement and route calculation until valid coordinates are provided

**Missing Data:**
- When mock data fails to load, display error message: "Unable to load safety data. Please refresh the page."
- Provide fallback to basic map functionality without safety scoring

**Incomplete Route Data:**
- When route calculation cannot find a path between markers, display: "Unable to calculate route. Please try different locations."
- Allow user to reposition markers

### User Interaction Errors

**Marker Placement:**
- If user attempts to place more than two markers, automatically remove the oldest marker and place the new one
- Provide visual feedback showing which marker was replaced

**Map Loading Failures:**
- If OpenStreetMap tiles fail to load, display error overlay: "Map tiles unavailable. Check your internet connection."
- Provide retry button to attempt reload

### Calculation Errors

**Safety Score Calculation:**
- If any metric is missing or invalid, use default neutral value (50) for that metric
- Log warning to console for debugging
- Continue with calculation using available data

**Division by Zero:**
- When calculating coverage density with zero area, return coverage value of 0
- Prevent application crash

### Emergency Module Errors

**SOS Panel:**
- If emergency contact data is unavailable, display generic emergency number (112)
- Always ensure SOS button remains functional

## Testing Strategy

### Overview

The testing strategy employs a dual approach combining property-based testing for universal correctness properties and unit testing for specific examples, edge cases, and integration points. This ensures comprehensive coverage while avoiding redundant test cases.

### Property-Based Testing

Property-based tests validate that universal properties hold across a wide range of generated inputs. Each correctness property defined in this document must be implemented as a property-based test.

**Testing Library:**
- **JavaScript**: Use `fast-check` library for property-based testing
- Install via: `npm install --save-dev fast-check`

**Configuration:**
- Each property test must run minimum 100 iterations
- Use appropriate generators for each data type (coordinates, scores, routes)
- Tag each test with a comment referencing the design property

**Test Tagging Format:**
```javascript
// Feature: safher-navigation, Property 1: Safety Score Range Invariant
test('safety score is always between 0 and 100', () => {
  fc.assert(
    fc.property(
      fc.integer({min: 0, max: 100}), // CCTV coverage
      fc.integer({min: 0, max: 100}), // Crowd density
      fc.integer({min: 0, max: 100}), // Traffic level
      (cctv, crowd, traffic) => {
        const score = calculateSafetyScore({cctv, crowd, traffic});
        return score >= 0 && score <= 100;
      }
    ),
    { numRuns: 100 }
  );
});
```

**Property Test Coverage:**
- Property 1: Generate random metric values, verify score range
- Property 2: Generate random metrics, verify weighted calculation formula
- Property 3: Generate random scores, verify color mapping
- Property 4: Generate all marker types, verify distinct icons
- Property 5: Generate route pairs with different crowd levels, verify score ordering
- Property 6: Generate routes with varying traffic, verify moderate traffic benefit
- Property 7: Generate multiple routes, verify highest score selection
- Property 8: Generate CCTV location sets, verify all rendered
- Property 9: Generate routes with crowd data, verify indicators displayed
- Property 10: Generate routes with traffic data, verify display
- Property 11: Generate viewport sizes, verify layout adaptation
- Property 12: Generate mock data, verify validation
- Property 13: Generate color pairs, verify contrast ratios

### Unit Testing

Unit tests focus on specific examples, edge cases, error conditions, and integration between components. Avoid writing excessive unit tests for scenarios already covered by property tests.

**Testing Framework:**
- **JavaScript**: Use Jest for unit testing
- Install via: `npm install --save-dev jest`

**Unit Test Focus Areas:**

1. **Specific Examples:**
   - Map initialization with default coordinates
   - First marker placement creates start marker
   - Second marker placement creates destination marker
   - SOS button click displays emergency panel
   - Legend toggle shows/hides legend panel

2. **Edge Cases:**
   - Empty CCTV location array
   - Route with zero crowd density
   - Single point route (start equals destination)
   - Maximum zoom level boundary
   - Minimum zoom level boundary

3. **Error Conditions:**
   - Invalid coordinate input (out of range)
   - Missing mock data file
   - Null route calculation result
   - Failed map tile loading
   - Emergency contact data unavailable

4. **Integration Points:**
   - Safety Engine provides scores to Map Module
   - Map Module triggers Visualization Layer updates
   - Marker placement triggers route calculation
   - Route calculation triggers safety score display

**Example Unit Tests:**

```javascript
describe('Map Module', () => {
  test('initializes map with default center coordinates', () => {
    const map = initializeMap('map-container', [28.6139, 77.2090], 13);
    expect(map.getCenter()).toEqual({lat: 28.6139, lng: 77.2090});
  });
  
  test('throws error for invalid latitude', () => {
    expect(() => {
      addMarker(map, [91, 77], 'start');
    }).toThrow('Invalid latitude');
  });
});

describe('Safety Engine', () => {
  test('returns 0 for route with no safety features', () => {
    const score = calculateSafetyScore({cctv: 0, crowd: 0, traffic: 0});
    expect(score).toBe(0);
  });
  
  test('returns 100 for route with maximum safety features', () => {
    const score = calculateSafetyScore({cctv: 100, crowd: 100, traffic: 100});
    expect(score).toBe(100);
  });
});
```

### Test Organization

```
tests/
├── unit/
│   ├── map-module.test.js
│   ├── safety-engine.test.js
│   ├── emergency-module.test.js
│   └── visualization-layer.test.js
├── property/
│   ├── safety-score-properties.test.js
│   ├── visualization-properties.test.js
│   └── data-validation-properties.test.js
└── integration/
    └── end-to-end.test.js
```

### Testing Priorities

1. **Critical Path**: Safety score calculation, route display, marker placement
2. **Safety Features**: SOS functionality, CCTV display, emergency contacts
3. **User Experience**: Responsive layout, color coding, legend display
4. **Data Integrity**: Mock data validation, coordinate validation
5. **Error Handling**: Invalid inputs, missing data, failed loads

### Continuous Testing

- Run unit tests on every code change
- Run property tests before commits
- Maintain test coverage above 80% for core modules
- Document any untestable requirements (performance, subjective UI)

## Future Enhancements

### AI-Powered CCTV Detection

Integrate computer vision models to automatically detect and verify CCTV camera locations from street view imagery, reducing reliance on manual data entry and improving coverage accuracy.

### Real-Time API Integration

Replace mock data with real-time APIs for:
- Live CCTV camera feeds and locations
- Real-time crowd density from mobile network data
- Live traffic conditions from transportation APIs
- Weather conditions affecting safety

### Wearable Device Integration

Connect with smartwatches and fitness trackers to:
- Provide haptic feedback for route guidance
- Enable quick SOS activation via wearable button
- Monitor user heart rate for distress detection
- Send automatic alerts if user deviates from safe route

### Companion Matching System

Implement a feature to connect users traveling similar routes:
- Match users with compatible routes and schedules
- Enable group travel for enhanced safety
- Provide in-app communication for coordination
- Verify user identities for trust and safety

### Machine Learning Route Optimization

Use historical safety data and incident reports to:
- Train ML models on actual safety outcomes
- Predict safety scores based on time of day and day of week
- Adapt recommendations based on user feedback
- Identify emerging safety patterns and risks

### Community Safety Reporting

Allow users to report safety concerns and incidents:
- Crowdsource real-time safety information
- Update safety scores based on recent reports
- Display safety alerts along routes
- Build community-driven safety database

### Multi-Modal Transportation

Extend beyond walking routes to include:
- Public transportation safety ratings
- Ride-share integration with safety scores
- Bicycle route safety assessment
- Combined multi-modal journey planning

### Offline Functionality

Enable core features without internet connectivity:
- Download map tiles for offline use
- Cache safety data for frequently traveled areas
- Store emergency contacts locally
- Sync data when connection restored
