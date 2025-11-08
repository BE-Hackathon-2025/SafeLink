# Location Services Setup Guide

## Overview
SafeLink uses location services to provide accurate, real-time location tracking for:
- Crime & Safety Map
- Job Opportunities (find nearby jobs)
- Education Resources (find nearby resources)
- Recovery Support (find nearby support centers)

## How Location Works

### 1. **Permission Request**
When you first use location features, the app will ask for permission to access your location. This is required for:
- Showing your current location on the map
- Finding nearby resources, jobs, and education opportunities
- Calculating distances to locations

### 2. **Location Accuracy**
The app uses the **best available accuracy** settings:
- GPS accuracy: ~5-10 meters (when outdoors)
- WiFi/Cell tower accuracy: ~50-100 meters (when indoors)
- Updates every 5 meters of movement
- Automatically validates location quality

### 3. **Location Features**

#### **Current Location**
- Tap "Use Current Location" in any location search
- The app will get your exact GPS coordinates
- Your location is shown on the map with a blue marker

#### **Location Search**
- Search for any address, city, or landmark
- Get directions and distance calculations
- View location on the map

#### **Distance Calculations**
- See how far resources are from your location
- Filter by maximum distance (1-50 miles)
- Sort by distance (nearest first)

## Setup Instructions

### For Users:

1. **Enable Location Services**
   - Go to Settings > Privacy & Security > Location Services
   - Make sure Location Services is ON
   - Find "SafeLink" in the list
   - Select "While Using the App" or "Always"

2. **Grant Permission**
   - When the app asks for location permission, tap "Allow"
   - This enables all location features

3. **Use Location Features**
   - Open the Crime & Safety Map
   - Tap "My Location" to center the map on your position
   - Use "Search Location" to find any address
   - In Job Opportunities, Education, or Recovery views:
     - Tap "Set Location" to enable location-based filtering
     - See distances to each resource
     - Filter and sort by distance

### For Developers:

1. **Info.plist Configuration**
   - ✅ `NSLocationWhenInUseUsageDescription` - Already configured
   - ✅ `NSLocationAlwaysAndWhenInUseUsageDescription` - Already configured
   - ✅ Location permissions are properly requested

2. **LocationService Settings**
   - Accuracy: `kCLLocationAccuracyBest` (most accurate)
   - Distance Filter: 5 meters (updates every 5m of movement)
   - Activity Type: `.other` (general location tracking)

3. **Testing Location**
   - Test on a real device (simulator location is limited)
   - Test in different scenarios:
     - Outdoors (GPS)
     - Indoors (WiFi/Cell)
     - While moving
     - Permission denied state

## Troubleshooting

### Location Not Working?

1. **Check Permissions**
   - Settings > Privacy & Security > Location Services
   - Make sure SafeLink has permission
   - Try toggling permission off and on

2. **Check Device Settings**
   - Make sure Location Services is enabled globally
   - Check if GPS is enabled
   - Ensure WiFi/Cellular is on (helps with accuracy)

3. **Check App Settings**
   - Make sure you granted permission when the app asked
   - Try closing and reopening the app

4. **Accuracy Issues**
   - Go outside for better GPS accuracy
   - Wait a few seconds for location to update
   - Move to a different area if location is stuck

### Common Issues

**"Location permission is required"**
- Solution: Go to Settings and enable location permission for SafeLink

**"Location services are disabled"**
- Solution: Enable Location Services in Settings > Privacy & Security

**"Unable to determine your location"**
- Solution: Go outside or wait a moment for GPS to lock on

**Location is inaccurate**
- Solution: Go outside for better GPS signal, or wait for location to update

## Privacy

- Location data is **only used locally** on your device
- Location is **never shared** with third parties
- Location is **not stored** permanently
- You can **disable location** at any time in Settings
- Location is only used when the app is in use (not in background)

## Best Practices

1. **Grant Permission**: Allow location access for the best experience
2. **Use Outdoors**: Better GPS accuracy when outside
3. **Wait for Update**: Location may take a few seconds to update
4. **Check Settings**: Ensure location services are enabled on your device

## Technical Details

### Location Accuracy Levels:
- **High Accuracy (GPS)**: 5-10 meters (outdoors)
- **Medium Accuracy (WiFi)**: 50-100 meters (indoors)
- **Low Accuracy (Cell)**: 100-1000 meters (poor signal)

### Update Frequency:
- Updates every 5 meters of movement
- Updates when location accuracy improves
- Stops updating when app is in background

### Battery Usage:
- Location tracking uses minimal battery
- Updates only when needed
- Stops automatically when not in use

