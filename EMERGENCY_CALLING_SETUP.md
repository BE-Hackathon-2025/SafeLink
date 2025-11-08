# Emergency Calling Setup Guide

## Overview
SafeLink AI now includes comprehensive emergency calling functionality that integrates with iOS calling capabilities. The app uses the `com.apple.developer.calling-app` entitlement to provide enhanced emergency calling features.

## ✅ Features

### 1. **Emergency Call Service**
- **Direct 911 Calling**: One-tap emergency call functionality
- **Location Sharing**: Automatically shares location with emergency services when available
- **Call History**: Logs emergency calls for safety tracking
- **Device Compatibility**: Checks if device can make phone calls

### 2. **SOS Alert System**
- **SOS Alert**: Immediate alert logging with location
- **Auto-Call Option**: Can automatically call 911 after alert
- **Alert History**: Tracks SOS alerts for safety

### 3. **Integration Points**

#### Sidebar Quick Actions
- **Emergency Call Button**: Confirmation dialog before calling 911
- **SOS Alert Button**: Options for alert-only or alert + call

#### Crime Report Creation
- **Emergency Urgency Prompt**: Alerts users when Emergency urgency is selected
- **Quick 911 Button**: Direct call button in emergency reports
- **Location Sharing**: Automatically includes location in emergency calls

## 🔧 Technical Implementation

### EmergencyCallingService
The service handles all emergency calling functionality:

```swift
// Make emergency call with location
EmergencyCallingService.shared.makeEmergencyCall(includeLocation: true)

// Send SOS alert
EmergencyCallingService.shared.makeSOSAlert(autoCall: true, includeLocation: true)

// Call specific emergency number
EmergencyCallingService.shared.callEmergencyNumber("911")
```

### Location Integration
- Uses `LocationService.shared` to get current location
- Formats location as: Latitude, Longitude, Address, Accuracy
- Shares location information with emergency services
- Works even if location permission is not fully granted (shares what's available)

### Call History
- Stores last 10 emergency calls in UserDefaults
- Stores last 10 SOS alerts in UserDefaults
- Includes timestamp and location information
- Can be accessed via:
  - `getEmergencyCallHistory()`
  - `getSOSAlertHistory()`

## 📱 User Experience

### Emergency Call Flow
1. User taps "Emergency Call" or "Call 911"
2. Confirmation dialog appears
3. User confirms call
4. Phone app opens with 911 dialed
5. Location is shared if available
6. Call is logged for history

### SOS Alert Flow
1. User taps "SOS Alert"
2. Options appear:
   - Alert & Call 911
   - Alert Only
   - Cancel
3. If "Alert & Call 911" is selected:
   - SOS alert is logged
   - 911 is called after 2-second delay
4. Location is included in alert log

### Emergency Report Flow
1. User selects "Emergency" urgency level
2. Alert appears reminding to call 911 for immediate emergencies
3. Quick "Call 911" button appears in the urgency section
4. User can call 911 or continue with report
5. Location is automatically shared if calling

## 🔒 Privacy & Safety

### Location Sharing
- Location is only shared when user explicitly initiates emergency call
- Location sharing can be disabled per call
- Location accuracy is included in shared information
- Address information is included if available

### Call Logging
- Emergency calls are logged locally on device
- SOS alerts are logged locally on device
- Logs include timestamp and location
- Logs are stored in UserDefaults (local only)
- Last 10 entries are kept (older entries are removed)

### Data Privacy
- No emergency calls are transmitted to external servers
- Location data is only used for emergency calls
- Call history is stored locally only
- User can clear history by uninstalling app

## 🎯 Best Practices

### For Users
1. **Immediate Emergencies**: Always call 911 directly first
2. **Location Services**: Enable location services for better emergency response
3. **Report After Call**: Submit crime reports after calling 911
4. **Test Calls**: Never make test emergency calls to 911

### For Developers
1. **Call Confirmation**: Always show confirmation before calling 911
2. **Location Sharing**: Always offer location sharing option
3. **Error Handling**: Handle cases where device cannot make calls
4. **History Management**: Keep call history limited (last 10 entries)
5. **Privacy**: Never transmit emergency call data to external servers

## 📋 Entitlements

### Required Entitlement
```xml
<key>com.apple.developer.calling-app</key>
<true/>
```

This entitlement:
- Allows app to be set as default for emergency calls
- Enables enhanced calling features
- Provides access to calling APIs

### Configuration
The entitlement is configured in `BridgeTheGap.entitlements`:
- ✅ Already added and enabled

## 🚀 Usage Examples

### Basic Emergency Call
```swift
// In your view
@StateObject private var emergencyService = EmergencyCallingService.shared

// Make call
Button("Call 911") {
    emergencyService.makeEmergencyCall(includeLocation: true)
}
```

### SOS Alert
```swift
// Send SOS alert with auto-call
emergencyService.makeSOSAlert(autoCall: true, includeLocation: true)

// Send SOS alert only (no call)
emergencyService.makeSOSAlert(autoCall: false, includeLocation: true)
```

### Check Call History
```swift
let history = emergencyService.getEmergencyCallHistory()
for entry in history {
    print(entry)
}
```

## ⚠️ Important Notes

1. **No Test Calls**: Never make test calls to 911
2. **Real Emergencies Only**: Use emergency calling for real emergencies only
3. **Location Accuracy**: Location accuracy depends on GPS signal strength
4. **Device Compatibility**: Some devices (iPads, iPod touches) cannot make calls
5. **Network Required**: Emergency calls require cellular network or Wi-Fi calling

## 🔄 Future Enhancements

Potential future improvements:
- Trusted contacts notification
- Emergency contact management
- Backend integration for emergency alerts
- Enhanced location sharing with emergency services
- Integration with emergency services APIs
- Voice-activated emergency calls
- Automated emergency reporting

## 📞 Support

For questions or issues with emergency calling:
1. Check device can make phone calls
2. Verify location services are enabled
3. Check network connectivity
4. Review call history for logged calls
5. Contact support if issues persist

---

**⚠️ Remember**: Emergency calling is for real emergencies only. Misuse may result in legal consequences.

