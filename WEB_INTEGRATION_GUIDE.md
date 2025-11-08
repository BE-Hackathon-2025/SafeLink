# Web Integration Guide

## Overview

The app now has full web integration for real-time data synchronization across all features. All data is fetched from and synchronized with Supabase in real-time.

## Architecture

### Core Services

1. **NetworkService** (`Services/NetworkService.swift`)
   - Handles all HTTP requests to Supabase
   - Supports GET, POST, PUT, PATCH, DELETE operations
   - Automatic JSON encoding/decoding
   - Error handling and retry logic

2. **SupabaseService** (`Services/SupabaseService.swift`)
   - High-level interface for Supabase operations
   - Real-time polling subscriptions
   - CRUD operations for all data types:
     - Crime Reports
     - Job Opportunities
     - Education Resources
     - Recovery Resources

3. **RealTimeUpdateService** (`Services/RealTimeUpdateService.swift`)
   - Manages real-time data synchronization
   - Polling-based updates (configurable intervals)
   - Caches data for offline access
   - Publishes updates via Combine and NotificationCenter

## Real-Time Updates

### Update Intervals

- **Crime Reports**: Every 30 seconds
- **Resources** (Jobs, Education, Recovery): Every 60 seconds
- **Location**: Every 10 seconds (handled by LocationService)

### How It Works

1. **Initial Load**: Data is fetched immediately when the app starts
2. **Periodic Updates**: Timers automatically fetch fresh data at configured intervals
3. **Manual Refresh**: Users can pull-to-refresh to get immediate updates
4. **Notifications**: Views are notified via `NotificationCenter` when data updates

## Data Flow

```
Supabase Database
    ↓
NetworkService (HTTP Requests)
    ↓
SupabaseService (Business Logic)
    ↓
RealTimeUpdateService (Caching & Notifications)
    ↓
Views (UI Updates)
```

## Usage in Views

### Fetching Data

```swift
@StateObject private var realTimeService = RealTimeUpdateService.shared

// Access cached data
let jobs = realTimeService.jobOpportunities
let reports = realTimeService.crimeReports
```

### Subscribing to Updates

```swift
.onReceive(NotificationCenter.default.publisher(for: .jobsUpdated)) {
    // Refresh UI when jobs update
    loadJobs()
}
```

### Submitting Data

```swift
let supabaseService = SupabaseService.shared

// Submit a crime report
let report = CrimeReport(...)
let submitted = try await supabaseService.submitCrimeReport(report)
```

## Supabase Tables

The app expects the following tables in your Supabase database:

1. **crime_reports**
   - Columns: id, timestamp, type, location (JSON), description, urgency, mediaURLs, isAnonymous, status

2. **job_opportunities**
   - Columns: id, title, company, location, description, requirements, isForExOffenders, isEntryLevel, salaryRange, applicationURL, postedDate, latitude, longitude, and all filter fields

3. **education_resources**
   - Columns: id, title, type, location (JSON), description, ageRange, isFree, contactInfo

4. **recovery_resources**
   - Columns: id, name, type, location (JSON), description, phoneNumber, website, schedule (JSON), isFree

## Error Handling

- Network errors are caught and logged
- Connection status is tracked in `RealTimeUpdateService.connectionStatus`
- Views can display connection errors to users
- Offline fallback: Cached data is used when network is unavailable

## Configuration

All Supabase configuration is in `Config/SupabaseConfig.swift`:

- **URL**: Your Supabase project URL
- **Anon Key**: Public key for client-side operations
- **Service Role Key**: Server-side only (not used in app)

## Next Steps

1. **Set up Supabase Tables**: Create the tables listed above with proper schemas
2. **Enable Row Level Security (RLS)**: Configure RLS policies for data access
3. **Set up Storage**: Configure Supabase Storage for media uploads (images/videos)
4. **Test Connection**: Verify the app can connect to your Supabase instance
5. **Monitor Usage**: Check Supabase dashboard for API usage and errors

## Real-Time Features

- ✅ Crime reports sync in real-time
- ✅ Job opportunities update automatically
- ✅ Education resources refresh periodically
- ✅ Recovery resources stay current
- ✅ Location-based filtering works with web data
- ✅ Offline caching for better performance

## Performance

- Data is cached locally for fast access
- Updates happen in the background
- UI updates are batched to prevent excessive refreshes
- Network requests are optimized with proper headers and timeouts

