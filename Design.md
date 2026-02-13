# SHEild AI Safety Application - Production Design Document

## 1. Overview

SHEild AI is a production-grade intelligent safety application designed to protect women and girls in India through AI-powered voice stress detection, real-time location tracking, and automated emergency response. The system operates autonomously, detecting distress situations without requiring manual activation, while providing comprehensive safety features including safe route recommendations and incident recording.

### 1.1 Design Goals

- **Real-time responsiveness**: Emergency detection and alert within 5 seconds
- **High availability**: 99.9% uptime for critical safety services
- **Scalability**: Support 100,000+ concurrent users with auto-scaling
- **Privacy-first**: End-to-end encryption and minimal data retention
- **Offline resilience**: Core features operational without network connectivity
- **Battery efficiency**: <5% battery consumption per hour in background mode

### 1.2 Technology Stack

**Mobile Application:**
- **Framework**: React Native (cross-platform iOS/Android)
- **State Management**: Redux Toolkit with Redux Persist
- **Audio Processing**: react-native-audio-recorder-player
- **Location Services**: react-native-geolocation-service
- **Background Tasks**: react-native-background-actions
- **Biometric Auth**: react-native-biometrics
- **Local Storage**: SQLite (react-native-sqlite-storage)
- **Encryption**: react-native-aes-crypto

**Backend Services:**
- **API Gateway**: Node.js with Express.js (REST) + Socket.io (WebSocket)
- **AI/ML Service**: Python with FastAPI
- **Message Queue**: Redis with Bull for job processing
- **Real-time Communication**: Socket.io for live tracking
- **SMS Gateway**: Twilio API
- **Push Notifications**: Firebase Cloud Messaging (FCM)

**AI/ML Stack:**
- **Framework**: PyTorch for model training and inference
- **Voice Processing**: librosa for audio feature extraction
- **Model Serving**: TorchServe for production inference
- **Speech Recognition**: Whisper (OpenAI) for safe word detection

**Data Storage:**
- **Primary Database**: PostgreSQL 15 with TimescaleDB extension (time-series data)
- **Cache Layer**: Redis 7.x for session management and rate limiting
- **Object Storage**: AWS S3 for encrypted audio recordings
- **CDN**: CloudFront for static assets and route map tiles

**Infrastructure:**
- **Cloud Provider**: AWS (primary), with multi-region deployment
- **Container Orchestration**: Amazon ECS with Fargate (serverless containers)
- **Load Balancer**: Application Load Balancer (ALB) with SSL termination
- **API Gateway**: AWS API Gateway for rate limiting and throttling
- **Monitoring**: CloudWatch, Prometheus, Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **CI/CD**: GitHub Actions with AWS CodeDeploy

**Security:**
- **Authentication**: JWT with refresh tokens
- **Encryption in Transit**: TLS 1.3
- **Encryption at Rest**: AES-256
- **Secrets Management**: AWS Secrets Manager
- **WAF**: AWS WAF for DDoS protection

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Mobile Application                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Voice Monitor│  │ GPS Tracker  │  │ UI Layer     │          │
│  │ (Background) │  │ (Background) │  │ (React Native)│         │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                  │                  │                   │
│  ┌──────┴──────────────────┴──────────────────┴───────┐          │
│  │         Local SQLite + Encrypted Storage           │          │
│  └────────────────────────┬───────────────────────────┘          │
└───────────────────────────┼──────────────────────────────────────┘
                            │ HTTPS/WSS (TLS 1.3)
                            │
┌───────────────────────────┼──────────────────────────────────────┐
│                           │  AWS Cloud Infrastructure            │
│                           ▼                                       │
│  ┌────────────────────────────────────────────────────┐          │
│  │         Application Load Balancer (ALB)            │          │
│  │              + AWS WAF + SSL Termination           │          │
│  └────────┬──────────────────────────┬────────────────┘          │
│           │                          │                            │
│           ▼                          ▼                            │
│  ┌────────────────┐        ┌────────────────────┐               │
│  │  API Gateway   │        │  WebSocket Server  │               │
│  │  (Express.js)  │        │    (Socket.io)     │               │
│  │  ECS Fargate   │        │    ECS Fargate     │               │
│  └────────┬───────┘        └─────────┬──────────┘               │
│           │                          │                            │
│           ├──────────┬───────────────┼──────────┬────────────┐  │
│           ▼          ▼               ▼          ▼            ▼  │
│  ┌────────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌──────┐│
│  │ AI/ML      │ │Emergency │ │Location  │ │ User    │ │Route ││
│  │ Service    │ │ Alert    │ │ Tracking │ │ Service │ │Advisor││
│  │ (FastAPI)  │ │ Service  │ │ Service  │ │         │ │      ││
│  │ PyTorch    │ │          │ │          │ │         │ │      ││
│  └─────┬──────┘ └────┬─────┘ └────┬─────┘ └────┬────┘ └───┬──┘│
│        │             │            │            │          │    │
│        └─────────────┴────────────┴────────────┴──────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────┐          │
│  │              Redis (Cache + Queue)                │          │
│  │         - Session Management                      │          │
│  │         - Job Queue (Bull)                        │          │
│  │         - Rate Limiting                           │          │
│  └───────────────────────────────────────────────────┘          │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────┐          │
│  │         PostgreSQL + TimescaleDB                  │          │
│  │         - User Data                               │          │
│  │         - Location History (time-series)          │          │
│  │         - Incident Reports                        │          │
│  │         - Multi-AZ Deployment                     │          │
│  └───────────────────────────────────────────────────┘          │
│                                                                  │
│  ┌───────────────────────────────────────────────────┐          │
│  │         AWS S3 (Encrypted Storage)                │          │
│  │         - Audio Recordings (AES-256)              │          │
│  │         - Lifecycle Policy (30-day retention)     │          │
│  └───────────────────────────────────────────────────┘          │
│                                                                  │
│  ┌───────────────────────────────────────────────────┐          │
│  │         External Services                         │          │
│  │         - Twilio (SMS)                            │          │
│  │         - FCM (Push Notifications)                │          │
│  │         - Google Maps API (Routes)                │          │
│  └───────────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 Microservices Architecture

The backend is decomposed into specialized microservices for scalability and maintainability:

**1. API Gateway Service**
- Entry point for all REST API requests
- Authentication and authorization
- Request validation and rate limiting
- Routes requests to appropriate microservices

**2. AI/ML Service (Voice Stress Detection)**
- Real-time audio processing and stress analysis
- Safe word detection using speech recognition
- Model inference with TorchServe
- Stress level computation (0-100 scale)

**3. Emergency Alert Service**
- Alert orchestration and dispatch
- SMS sending via Twilio
- Push notification via FCM
- Retry logic with exponential backoff
- Alert status tracking

**4. Location Tracking Service**
- Real-time GPS coordinate processing
- Location history storage (time-series)
- Geofencing and safe zone detection
- Fallback positioning (cell tower, WiFi)

**5. User Service**
- User registration and authentication
- Profile management
- Trusted contacts management
- Settings and preferences

**6. Route Advisor Service**
- Safe route calculation
- Safety score computation
- Integration with Google Maps API
- Historical incident data analysis

**7. Recording Service**
- Audio recording management
- Encryption and upload to S3
- Recording lifecycle management
- Secure download URLs generation

**8. WebSocket Service**
- Real-time bidirectional communication
- Live location streaming to trusted contacts
- Emergency status updates
- Connection management and heartbeat

### 2.3 Data Flow Architecture

**Emergency Detection Flow:**

```
1. Mobile App (Background)
   ├─> Continuous audio capture (16kHz sampling)
   └─> Local audio buffer (3-second window)
       │
2. Voice Stress Detection
   ├─> Send audio chunk to AI/ML Service (HTTPS)
   ├─> Extract audio features (MFCC, pitch, energy)
   ├─> Run inference on stress detection model
   └─> Return stress_level (0-100)
       │
3. Stress Level Evaluation (Mobile App)
   ├─> If stress_level > threshold for 3 consecutive seconds
   │   └─> Trigger Emergency Mode
   └─> If Safe_Word detected
       └─> Trigger Emergency Mode (bypass threshold)
       │
4. Emergency Mode Activation
   ├─> Start audio recording
   ├─> Start GPS tracking (10-second intervals)
   ├─> Show 15-second cancellation prompt (unless Safe_Word)
   └─> If not cancelled:
       │
5. Alert Dispatch (Emergency Alert Service)
   ├─> Create Alert_Package:
   │   ├─> user_id, timestamp
   │   ├─> GPS coordinates + accuracy
   │   ├─> emergency_status
   │   └─> live_tracking_link
   ├─> Send SMS to all Trusted_Contacts (Twilio)
   ├─> Send Push Notifications (FCM)
   └─> Retry failed deliveries (5 attempts, 30s interval)
       │
6. Live Tracking (WebSocket Service)
   ├─> Establish WebSocket connections with Trusted_Contacts
   ├─> Stream GPS updates every 10 seconds
   └─> Continue until Emergency Mode deactivated or 2 hours elapsed
       │
7. Recording Upload (Recording Service)
   ├─> Encrypt audio with AES-256
   ├─> Upload to S3 with server-side encryption
   ├─> Store metadata in PostgreSQL
   └─> Generate secure download URL (pre-signed, 24-hour expiry)
```

**Safe Route Recommendation Flow:**

```
1. User Request
   ├─> Origin and destination coordinates
   ├─> Current time of day
   └─> User preferences (sensitivity level)
       │
2. Route Advisor Service
   ├─> Query Google Maps API for multiple route options
   ├─> For each route:
   │   ├─> Analyze waypoints
   │   ├─> Query historical incident database
   │   ├─> Check proximity to police stations, hospitals
   │   ├─> Evaluate lighting conditions (time-based)
   │   ├─> Assess population density (POI data)
   │   └─> Compute safety_score (0-100)
   ├─> Rank routes by safety_score
   └─> Return top 3 routes with scores
       │
3. Mobile App Display
   ├─> Show routes on map with color coding
   ├─> Display safety scores and reasoning
   └─> Allow user selection
```

## 3. Component Design

### 3.1 Mobile Application Architecture

**Layer Structure:**

```
┌─────────────────────────────────────────────────────┐
│              Presentation Layer                      │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │ Home Screen  │  │ Map Screen   │  │ Settings  │ │
│  │ Emergency UI │  │ Route View   │  │ Profile   │ │
│  └──────────────┘  └──────────────┘  └───────────┘ │
└────────────────────────┬────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────┐
│              Business Logic Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │ Emergency    │  │ Location     │  │ Audio     │ │
│  │ Manager      │  │ Manager      │  │ Manager   │ │
│  └──────────────┘  └──────────────┘  └───────────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │ Alert        │  │ Route        │  │ Auth      │ │
│  │ Manager      │  │ Manager      │  │ Manager   │ │
│  └──────────────┘  └──────────────┘  └───────────┘ │
└────────────────────────┬────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────┐
│              Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │ API Client   │  │ WebSocket    │  │ Local DB  │ │
│  │ (REST)       │  │ Client       │  │ (SQLite)  │ │
│  └──────────────┘  └──────────────┘  └───────────┘ │
│  ┌──────────────┐  ┌──────────────┐                │
│  │ Secure       │  │ Cache        │                │
│  │ Storage      │  │ Manager      │                │
│  └──────────────┘  └──────────────┘                │
└─────────────────────────────────────────────────────┘
```

**Background Services:**

1. **Voice Monitoring Service**
   - Runs continuously in background
   - Captures audio in 3-second windows
   - Sends audio chunks to AI/ML service
   - Processes stress level responses
   - Triggers emergency mode when threshold exceeded

2. **Location Tracking Service**
   - Monitors GPS position continuously
   - Updates location every 10 seconds in emergency mode
   - Uses battery-optimized tracking in normal mode
   - Implements fallback positioning strategies
   - Queues location updates when offline

3. **Heartbeat Service**
   - Maintains WebSocket connection
   - Sends periodic heartbeat messages
   - Reconnects on connection loss
   - Synchronizes queued data on reconnection

**State Management:**

Redux store structure:
```javascript
{
  auth: {
    user: { id, name, phone, email },
    token: "jwt_token",
    isAuthenticated: boolean
  },
  emergency: {
    isActive: boolean,
    startTime: timestamp,
    stressLevel: number,
    cancellationTimer: number,
    alertsSent: boolean
  },
  location: {
    current: { lat, lng, accuracy, timestamp },
    history: [...],
    tracking: boolean
  },
  contacts: {
    trusted: [...],
    emergency: [...]
  },
  settings: {
    safeWord: string,
    sensitivity: "low" | "medium" | "high",
    language: string,
    notifications: boolean
  },
  recording: {
    isRecording: boolean,
    duration: number,
    uploadStatus: "pending" | "uploading" | "completed"
  }
}
```

### 3.2 AI/ML Service - Voice Stress Detection

**Model Architecture:**

The voice stress detection system uses a hybrid deep learning approach:

```
Audio Input (16kHz, mono)
    │
    ▼
┌─────────────────────────────────────┐
│  Audio Preprocessing                │
│  - Noise reduction (spectral gating)│
│  - Normalization                    │
│  - Windowing (3-second chunks)      │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│  Feature Extraction                 │
│  - MFCC (13 coefficients)           │
│  - Pitch (F0) extraction            │
│  - Energy/Intensity                 │
│  - Zero-crossing rate               │
│  - Spectral features                │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│  Deep Learning Model                │
│  ┌───────────────────────────────┐  │
│  │ CNN Layers (feature learning) │  │
│  │ - Conv1D (64 filters)         │  │
│  │ - Conv1D (128 filters)        │  │
│  │ - MaxPooling                  │  │
│  └──────────┬────────────────────┘  │
│             │                        │
│  ┌──────────┴────────────────────┐  │
│  │ LSTM Layers (temporal)        │  │
│  │ - Bidirectional LSTM (128)    │  │
│  │ - Dropout (0.3)               │  │
│  └──────────┬────────────────────┘  │
│             │                        │
│  ┌──────────┴────────────────────┐  │
│  │ Dense Layers                  │  │
│  │ - Dense (64, ReLU)            │  │
│  │ - Dense (1, Sigmoid)          │  │
│  └──────────┬────────────────────┘  │
└─────────────┼────────────────────────┘
              │
              ▼
        Stress Score (0-100)
```

**Training Data:**
- Emotional speech datasets (RAVDESS, TESS, SAVEE)
- Stress-specific datasets (custom collected)
- Augmented with noise, pitch shifts, time stretching
- Balanced classes: calm, stressed, fearful, panicked

**Model Performance Targets:**
- Accuracy: >90% on validation set
- Inference time: <200ms per 3-second chunk
- False positive rate: <5%
- False negative rate: <2% (prioritize safety)

**Safe Word Detection:**

Uses OpenAI Whisper (tiny model) for speech-to-text:
```
Audio Input
    │
    ▼
Whisper Model (tiny)
    │
    ▼
Transcribed Text
    │
    ▼
Fuzzy Matching (Levenshtein distance)
    │
    ▼
Safe Word Match (>95% confidence)
```

**Deployment:**
- Model served via TorchServe
- GPU-accelerated inference (NVIDIA T4)
- Batch processing for efficiency
- Model versioning and A/B testing support

### 3.3 Emergency Alert Service

**Alert Orchestration:**

```python
class AlertOrchestrator:
    """
    Manages emergency alert dispatch with retry logic
    """
    
    async def dispatch_emergency_alert(
        self,
        user_id: str,
        location: Location,
        emergency_type: str
    ) -> AlertResult:
        """
        Dispatch alerts to all trusted contacts
        """
        # 1. Create alert package
        alert_package = self.create_alert_package(
            user_id, location, emergency_type
        )
        
        # 2. Get trusted contacts
        contacts = await self.get_trusted_contacts(user_id)
        
        # 3. Dispatch in parallel
        tasks = [
            self.send_sms(contact, alert_package),
            self.send_push_notification(contact, alert_package)
        ]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # 4. Handle failures with retry queue
        for contact, result in zip(contacts, results):
            if isinstance(result, Exception):
                await self.queue_retry(contact, alert_package)
        
        # 5. Log alert dispatch
        await self.log_alert(user_id, alert_package, results)
        
        return AlertResult(success=True, contacts_notified=len(contacts))
```

**SMS Template (Multi-language):**

English:
```
🚨 EMERGENCY ALERT 🚨
{user_name} needs help!
Location: {address}
Time: {timestamp}
Track live: {tracking_link}
- SHEild AI Safety
```

Hindi:
```
🚨 आपातकालीन चेतावनी 🚨
{user_name} को मदद चाहिए!
स्थान: {address}
समय: {timestamp}
लाइव ट्रैक करें: {tracking_link}
- SHEild AI Safety
```

**Retry Strategy:**
- Initial attempt: Immediate
- Retry 1: 30 seconds
- Retry 2: 1 minute
- Retry 3: 2 minutes
- Retry 4: 5 minutes
- Retry 5: 10 minutes
- After 5 failures: Log critical error, notify system admin

**Rate Limiting:**
- Per user: Max 10 emergency alerts per hour (prevent abuse)
- Per contact: Max 50 SMS per day
- System-wide: 1000 alerts per minute (scale threshold)

### 3.4 Location Tracking Service

**GPS Tracking Strategy:**

```python
class LocationTracker:
    """
    Manages location tracking with battery optimization
    """
    
    def __init__(self):
        self.tracking_mode = "normal"  # normal, emergency, low_battery
        self.update_intervals = {
            "normal": 300,      # 5 minutes
            "emergency": 10,    # 10 seconds
            "low_battery": 30   # 30 seconds
        }
    
    async def track_location(self):
        """
        Continuous location tracking with adaptive intervals
        """
        while self.is_tracking:
            location = await self.get_current_location()
            
            if location.accuracy > 20:  # meters
                # Try fallback positioning
                location = await self.get_fallback_location()
            
            await self.store_location(location)
            
            if self.tracking_mode == "emergency":
                await self.stream_to_websocket(location)
            
            interval = self.update_intervals[self.tracking_mode]
            await asyncio.sleep(interval)
    
    async def get_fallback_location(self) -> Location:
        """
        Fallback positioning when GPS unavailable
        """
        # Try WiFi positioning
        wifi_location = await self.wifi_positioning()
        if wifi_location:
            return wifi_location
        
        # Try cell tower triangulation
        cell_location = await self.cell_tower_positioning()
        if cell_location:
            return cell_location
        
        # Return last known location
        return await self.get_last_known_location()
```

**Location Data Model:**

```python
class Location:
    latitude: float          # Decimal degrees
    longitude: float         # Decimal degrees
    accuracy: float          # Meters
    altitude: Optional[float]
    speed: Optional[float]   # m/s
    heading: Optional[float] # Degrees
    timestamp: datetime
    source: str              # "gps", "wifi", "cell", "cached"
```

**Time-Series Storage (TimescaleDB):**

```sql
-- Hypertable for efficient time-series queries
CREATE TABLE location_history (
    id BIGSERIAL,
    user_id UUID NOT NULL,
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    accuracy FLOAT NOT NULL,
    altitude FLOAT,
    speed FLOAT,
    heading FLOAT,
    source VARCHAR(20) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    emergency_mode BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (user_id, timestamp)
);

-- Convert to hypertable
SELECT create_hypertable('location_history', 'timestamp');

-- Create indexes
CREATE INDEX idx_location_user_time ON location_history (user_id, timestamp DESC);
CREATE INDEX idx_location_emergency ON location_history (user_id, emergency_mode, timestamp DESC);

-- Retention policy (90 days)
SELECT add_retention_policy('location_history', INTERVAL '90 days');
```

### 3.5 Route Advisor Service

**Safety Score Calculation:**

```python
class RouteAdvisor:
    """
    Calculates safe routes with safety scoring
    """
    
    def calculate_safety_score(
        self,
        route: Route,
        time_of_day: datetime,
        user_preferences: UserPreferences
    ) -> float:
        """
        Compute safety score (0-100) for a route
        """
        score = 100.0
        
        # Factor 1: Historical incidents (weight: 0.35)
        incident_penalty = self.analyze_incidents(route)
        score -= incident_penalty * 0.35
        
        # Factor 2: Lighting conditions (weight: 0.25)
        lighting_score = self.evaluate_lighting(route, time_of_day)
        score -= (100 - lighting_score) * 0.25
        
        # Factor 3: Population density (weight: 0.20)
        density_score = self.evaluate_population_density(route)
        score -= (100 - density_score) * 0.20
        
        # Factor 4: Proximity to safe places (weight: 0.15)
        safe_places_score = self.evaluate_safe_places(route)
        score -= (100 - safe_places_score) * 0.15
        
        # Factor 5: Road type (weight: 0.05)
        road_score = self.evaluate_road_type(route)
        score -= (100 - road_score) * 0.05
        
        # Adjust for time of day
        if time_of_day.hour >= 20 or time_of_day.hour <= 6:
            # Night time: increase lighting and density weights
            lighting_penalty = (100 - lighting_score) * 0.15
            density_penalty = (100 - density_score) * 0.10
            score -= (lighting_penalty + density_penalty)
        
        return max(0, min(100, score))
    
    def analyze_incidents(self, route: Route) -> float:
        """
        Analyze historical incidents along route
        Returns penalty (0-100)
        """
        incidents = self.query_incidents_near_route(route, radius=500)
        
        # Weight recent incidents more heavily
        weighted_count = 0
        for incident in incidents:
            days_ago = (datetime.now() - incident.date).days
            weight = 1.0 / (1 + days_ago / 30)  # Decay over 30 days
            weighted_count += weight * incident.severity
        
        # Normalize to 0-100 scale
        return min(100, weighted_count * 10)
    
    def evaluate_lighting(self, route: Route, time: datetime) -> float:
        """
        Evaluate street lighting along route
        Returns score (0-100)
        """
        if time.hour >= 6 and time.hour <= 18:
            return 100  # Daylight
        
        # Query street light database
        waypoints = route.get_waypoints(interval=100)  # Every 100m
        lit_waypoints = 0
        
        for waypoint in waypoints:
            if self.has_street_lighting(waypoint):
                lit_waypoints += 1
        
        return (lit_waypoints / len(waypoints)) * 100
    
    def evaluate_population_density(self, route: Route) -> float:
        """
        Evaluate population density along route
        Returns score (0-100)
        """
        waypoints = route.get_waypoints(interval=200)
        density_scores = []
        
        for waypoint in waypoints:
            # Query POI density (shops, restaurants, etc.)
            poi_count = self.count_pois_nearby(waypoint, radius=100)
            density_scores.append(min(100, poi_count * 5))
        
        return sum(density_scores) / len(density_scores)
    
    def evaluate_safe_places(self, route: Route) -> float:
        """
        Evaluate proximity to police stations, hospitals
        Returns score (0-100)
        """
        safe_places = self.query_safe_places_near_route(route, radius=1000)
        
        # Count different types
        police_stations = len([p for p in safe_places if p.type == "police"])
        hospitals = len([p for p in safe_places if p.type == "hospital"])
        public_buildings = len([p for p in safe_places if p.type == "public"])
        
        score = (police_stations * 20) + (hospitals * 15) + (public_buildings * 5)
        return min(100, score)
```

**Route Recommendation API:**

```python
@router.post("/routes/recommend")
async def recommend_safe_routes(
    request: RouteRequest,
    current_user: User = Depends(get_current_user)
) -> RouteResponse:
    """
    Recommend safe routes from origin to destination
    """
    # Get multiple route options from Google Maps
    routes = await maps_client.get_routes(
        origin=request.origin,
        destination=request.destination,
        alternatives=True,
        mode="walking"
    )
    
    # Calculate safety score for each route
    scored_routes = []
    for route in routes:
        safety_score = route_advisor.calculate_safety_score(
            route=route,
            time_of_day=datetime.now(),
            user_preferences=current_user.preferences
        )
        scored_routes.append({
            "route": route,
            "safety_score": safety_score,
            "duration": route.duration,
            "distance": route.distance
        })
    
    # Sort by safety score (descending)
    scored_routes.sort(key=lambda x: x["safety_score"], reverse=True)
    
    return RouteResponse(routes=scored_routes[:3])
```

## 4. API Structure

### 4.1 REST API Endpoints

**Base URL:** `https://api.sheild.ai/v1`

**Authentication:** Bearer token (JWT) in Authorization header

#### 4.1.1 Authentication Endpoints

**POST /auth/register**
```json
Request:
{
  "name": "string",
  "phone": "string",
  "email": "string",
  "password": "string",
  "language": "en" | "hi" | "ta" | "te" | "bn" | "mr" | "gu"
}

Response (201):
{
  "user": {
    "id": "uuid",
    "name": "string",
    "phone": "string",
    "email": "string",
    "language": "string",
    "created_at": "timestamp"
  },
  "tokens": {
    "access_token": "jwt_string",
    "refresh_token": "jwt_string",
    "expires_in": 3600
  }
}

Errors:
- 400: Invalid input data
- 409: User already exists
```

**POST /auth/login**
```json
Request:
{
  "phone": "string",
  "password": "string"
}

Response (200):
{
  "user": { /* user object */ },
  "tokens": { /* tokens object */ }
}

Errors:
- 401: Invalid credentials
- 404: User not found
```

**POST /auth/refresh**
```json
Request:
{
  "refresh_token": "string"
}

Response (200):
{
  "access_token": "jwt_string",
  "expires_in": 3600
}

Errors:
- 401: Invalid or expired refresh token
```

**POST /auth/biometric/register**
```json
Request:
{
  "public_key": "string",
  "device_id": "string"
}

Response (200):
{
  "biometric_id": "uuid",
  "registered": true
}
```

**POST /auth/biometric/verify**
```json
Request:
{
  "biometric_id": "uuid",
  "signature": "string"
}

Response (200):
{
  "tokens": { /* tokens object */ }
}
```

#### 4.1.2 User Management Endpoints

**GET /users/me**
```json
Response (200):
{
  "id": "uuid",
  "name": "string",
  "phone": "string",
  "email": "string",
  "language": "string",
  "settings": {
    "safe_word": "string",
    "sensitivity": "low" | "medium" | "high",
    "notifications_enabled": boolean,
    "parental_monitoring": boolean
  },
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

**PATCH /users/me**
```json
Request:
{
  "name": "string",
  "email": "string",
  "language": "string"
}

Response (200):
{
  "user": { /* updated user object */ }
}
```

**PATCH /users/me/settings**
```json
Request:
{
  "safe_word": "string",
  "sensitivity": "low" | "medium" | "high",
  "notifications_enabled": boolean
}

Response (200):
{
  "settings": { /* updated settings */ }
}
```

**DELETE /users/me**
```json
Response (204):
No content

Note: Triggers async deletion of all user data within 24 hours
```

#### 4.1.3 Trusted Contacts Endpoints

**GET /contacts/trusted**
```json
Response (200):
{
  "contacts": [
    {
      "id": "uuid",
      "name": "string",
      "phone": "string",
      "relationship": "string",
      "language": "string",
      "created_at": "timestamp"
    }
  ]
}
```

**POST /contacts/trusted**
```json
Request:
{
  "name": "string",
  "phone": "string",
  "relationship": "string",
  "language": "en" | "hi" | "ta" | "te" | "bn" | "mr" | "gu"
}

Response (201):
{
  "contact": { /* contact object */ }
}

Errors:
- 400: Invalid phone number
- 409: Contact already exists
```

**PUT /contacts/trusted/{contact_id}**
```json
Request:
{
  "name": "string",
  "phone": "string",
  "relationship": "string",
  "language": "string"
}

Response (200):
{
  "contact": { /* updated contact */ }
}
```

**DELETE /contacts/trusted/{contact_id}**
```json
Response (204):
No content
```

**POST /contacts/trusted/test-alert**
```json
Request:
{
  "contact_id": "uuid"
}

Response (200):
{
  "test_sent": true,
  "message": "Test alert sent successfully"
}
```

#### 4.1.4 Emergency Endpoints

**POST /emergency/activate**
```json
Request:
{
  "trigger_type": "stress_detection" | "safe_word" | "manual",
  "location": {
    "latitude": number,
    "longitude": number,
    "accuracy": number,
    "timestamp": "timestamp"
  },
  "stress_level": number  // 0-100, optional
}

Response (200):
{
  "emergency_id": "uuid",
  "status": "active",
  "alerts_sent": number,
  "tracking_link": "string",
  "cancellation_deadline": "timestamp"  // null if safe_word trigger
}

Errors:
- 429: Too many emergency activations (rate limit)
```

**POST /emergency/{emergency_id}/cancel**
```json
Request:
{
  "reason": "false_alarm" | "resolved"
}

Response (200):
{
  "emergency_id": "uuid",
  "status": "cancelled",
  "cancelled_at": "timestamp"
}

Errors:
- 404: Emergency not found
- 410: Cancellation window expired
```

**POST /emergency/{emergency_id}/safe-message**
```json
Request:
{
  "message": "string"  // Optional custom message
}

Response (200):
{
  "sent_to": number,
  "message": "I am safe now. Thank you for your concern."
}
```

**GET /emergency/history**
```json
Query Parameters:
- limit: number (default: 20, max: 100)
- offset: number (default: 0)
- status: "active" | "cancelled" | "resolved"

Response (200):
{
  "emergencies": [
    {
      "id": "uuid",
      "trigger_type": "string",
      "status": "string",
      "location": { /* location object */ },
      "alerts_sent": number,
      "created_at": "timestamp",
      "resolved_at": "timestamp"
    }
  ],
  "total": number,
  "limit": number,
  "offset": number
}
```

#### 4.1.5 Location Endpoints

**POST /location/update**
```json
Request:
{
  "latitude": number,
  "longitude": number,
  "accuracy": number,
  "altitude": number,
  "speed": number,
  "heading": number,
  "timestamp": "timestamp",
  "emergency_mode": boolean
}

Response (200):
{
  "location_id": "uuid",
  "stored": true
}
```

**POST /location/batch**
```json
Request:
{
  "locations": [
    { /* location object */ },
    { /* location object */ }
  ]
}

Response (200):
{
  "stored": number,
  "failed": number
}

Note: Used for syncing queued locations after offline period
```

**GET /location/history**
```json
Query Parameters:
- start_time: timestamp
- end_time: timestamp
- limit: number (default: 100, max: 1000)

Response (200):
{
  "locations": [
    { /* location object */ }
  ],
  "total": number
}
```

**GET /location/current/{user_id}**
```json
Note: Only accessible by trusted contacts during active emergency

Response (200):
{
  "location": { /* location object */ },
  "emergency_status": "active",
  "last_updated": "timestamp"
}

Errors:
- 403: Not authorized (not a trusted contact or no active emergency)
- 404: User not found
```

#### 4.1.6 Voice Analysis Endpoints

**POST /voice/analyze**
```json
Request (multipart/form-data):
- audio: file (WAV, 16kHz, mono, 3-second chunk)
- timestamp: string

Response (200):
{
  "stress_level": number,  // 0-100
  "confidence": number,    // 0-1
  "safe_word_detected": boolean,
  "processing_time_ms": number
}

Errors:
- 400: Invalid audio format
- 413: Audio file too large
- 422: Audio quality insufficient
```

**POST /voice/safe-word/configure**
```json
Request:
{
  "safe_word": "string",  // 2-4 words
  "language": "string"
}

Response (200):
{
  "safe_word_configured": true,
  "language": "string"
}

Errors:
- 400: Invalid safe word (too short/long)
```

**POST /voice/safe-word/test**
```json
Request (multipart/form-data):
- audio: file

Response (200):
{
  "detected": boolean,
  "confidence": number,
  "transcription": "string"
}
```

#### 4.1.7 Route Advisor Endpoints

**POST /routes/recommend**
```json
Request:
{
  "origin": {
    "latitude": number,
    "longitude": number
  },
  "destination": {
    "latitude": number,
    "longitude": number
  },
  "mode": "walking" | "driving",
  "time": "timestamp"  // Optional, defaults to now
}

Response (200):
{
  "routes": [
    {
      "id": "string",
      "safety_score": number,  // 0-100
      "duration": number,      // seconds
      "distance": number,      // meters
      "polyline": "string",    // Encoded polyline
      "waypoints": [
        {
          "latitude": number,
          "longitude": number,
          "safety_factors": {
            "lighting": number,
            "population_density": number,
            "incident_history": number,
            "safe_places_nearby": number
          }
        }
      ],
      "safety_summary": {
        "police_stations_nearby": number,
        "hospitals_nearby": number,
        "well_lit_percentage": number,
        "recent_incidents": number
      }
    }
  ]
}

Errors:
- 400: Invalid coordinates
- 404: No routes found
```

**GET /routes/incidents**
```json
Query Parameters:
- latitude: number
- longitude: number
- radius: number (meters, max: 5000)
- days: number (default: 30, max: 365)

Response (200):
{
  "incidents": [
    {
      "id": "uuid",
      "type": "string",
      "severity": number,  // 1-5
      "location": { /* location object */ },
      "date": "timestamp",
      "description": "string"
    }
  ],
  "total": number
}
```

#### 4.1.8 Recording Endpoints

**POST /recordings/upload**
```json
Request (multipart/form-data):
- audio: file (encrypted)
- emergency_id: string
- duration: number
- timestamp: string

Response (200):
{
  "recording_id": "uuid",
  "uploaded": true,
  "size_bytes": number,
  "retention_until": "timestamp"
}

Errors:
- 400: Invalid file format
- 413: File too large (max 100MB)
```

**GET /recordings/{recording_id}**
```json
Response (200):
{
  "recording_id": "uuid",
  "emergency_id": "uuid",
  "duration": number,
  "size_bytes": number,
  "created_at": "timestamp",
  "download_url": "string",  // Pre-signed URL, 24-hour expiry
  "expires_at": "timestamp"
}

Errors:
- 403: Not authorized
- 404: Recording not found
```

**GET /recordings**
```json
Query Parameters:
- limit: number (default: 20)
- offset: number (default: 0)

Response (200):
{
  "recordings": [
    {
      "recording_id": "uuid",
      "emergency_id": "uuid",
      "duration": number,
      "created_at": "timestamp"
    }
  ],
  "total": number
}
```

**DELETE /recordings/{recording_id}**
```json
Response (204):
No content

Note: Permanently deletes recording from S3
```

### 4.2 WebSocket API

**Connection URL:** `wss://api.sheild.ai/v1/ws`

**Authentication:** JWT token in query parameter or initial message

#### 4.2.1 Connection Flow

```javascript
// Client connects
const ws = new WebSocket('wss://api.sheild.ai/v1/ws?token=JWT_TOKEN');

// Server sends connection acknowledgment
{
  "type": "connection_ack",
  "client_id": "uuid",
  "timestamp": "timestamp"
}

// Client subscribes to emergency tracking
{
  "type": "subscribe",
  "channel": "emergency_tracking",
  "emergency_id": "uuid"
}

// Server confirms subscription
{
  "type": "subscription_ack",
  "channel": "emergency_tracking",
  "emergency_id": "uuid"
}
```

#### 4.2.2 Message Types

**Location Update (Server → Client)**
```json
{
  "type": "location_update",
  "emergency_id": "uuid",
  "user_id": "uuid",
  "location": {
    "latitude": number,
    "longitude": number,
    "accuracy": number,
    "speed": number,
    "heading": number,
    "timestamp": "timestamp"
  }
}
```

**Emergency Status Update (Server → Client)**
```json
{
  "type": "emergency_status",
  "emergency_id": "uuid",
  "status": "active" | "cancelled" | "resolved",
  "timestamp": "timestamp",
  "message": "string"
}
```

**Heartbeat (Bidirectional)**
```json
{
  "type": "ping"
}

{
  "type": "pong",
  "timestamp": "timestamp"
}
```

**Error (Server → Client)**
```json
{
  "type": "error",
  "code": "string",
  "message": "string",
  "timestamp": "timestamp"
}
```

**Unsubscribe (Client → Server)**
```json
{
  "type": "unsubscribe",
  "channel": "emergency_tracking",
  "emergency_id": "uuid"
}
```

#### 4.2.3 Connection Management

- **Heartbeat interval**: 30 seconds
- **Connection timeout**: 60 seconds without heartbeat
- **Automatic reconnection**: Exponential backoff (1s, 2s, 4s, 8s, 16s, max 30s)
- **Message queue**: Buffer up to 100 messages during disconnection
- **Max connections per user**: 5 (prevent abuse)

## 5. Database Schema

### 5.1 PostgreSQL Schema

**users table**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    language VARCHAR(5) DEFAULT 'en',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    deleted_at TIMESTAMPTZ,
    
    CONSTRAINT valid_language CHECK (language IN ('en', 'hi', 'ta', 'te', 'bn', 'mr', 'gu'))
);

CREATE INDEX idx_users_phone ON users(phone) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;
```

**user_settings table**
```sql
CREATE TABLE user_settings (
    user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    safe_word VARCHAR(100),
    safe_word_hash VARCHAR(255),  -- Hashed for privacy
    sensitivity VARCHAR(10) DEFAULT 'medium',
    notifications_enabled BOOLEAN DEFAULT TRUE,
    parental_monitoring BOOLEAN DEFAULT FALSE,
    stress_threshold INTEGER DEFAULT 75,  -- 0-100
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_sensitivity CHECK (sensitivity IN ('low', 'medium', 'high')),
    CONSTRAINT valid_threshold CHECK (stress_threshold BETWEEN 0 AND 100)
);
```

**trusted_contacts table**
```sql
CREATE TABLE trusted_contacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    relationship VARCHAR(100),
    language VARCHAR(5) DEFAULT 'en',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_language CHECK (language IN ('en', 'hi', 'ta', 'te', 'bn', 'mr', 'gu')),
    UNIQUE(user_id, phone)
);

CREATE INDEX idx_trusted_contacts_user ON trusted_contacts(user_id);
```

**emergencies table**
```sql
CREATE TABLE emergencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    trigger_type VARCHAR(20) NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    stress_level INTEGER,
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    accuracy FLOAT NOT NULL,
    alerts_sent INTEGER DEFAULT 0,
    tracking_link VARCHAR(500),
    cancellation_deadline TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    resolved_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ,
    
    CONSTRAINT valid_trigger CHECK (trigger_type IN ('stress_detection', 'safe_word', 'manual')),
    CONSTRAINT valid_status CHECK (status IN ('active', 'cancelled', 'resolved')),
    CONSTRAINT valid_stress CHECK (stress_level IS NULL OR stress_level BETWEEN 0 AND 100)
);

CREATE INDEX idx_emergencies_user ON emergencies(user_id, created_at DESC);
CREATE INDEX idx_emergencies_status ON emergencies(status, created_at DESC);
CREATE INDEX idx_emergencies_active ON emergencies(user_id, status) WHERE status = 'active';
```

**location_history table (TimescaleDB hypertable)**
```sql
CREATE TABLE location_history (
    id BIGSERIAL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    emergency_id UUID REFERENCES emergencies(id) ON DELETE SET NULL,
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    accuracy FLOAT NOT NULL,
    altitude FLOAT,
    speed FLOAT,
    heading FLOAT,
    source VARCHAR(20) NOT NULL,
    emergency_mode BOOLEAN DEFAULT FALSE,
    timestamp TIMESTAMPTZ NOT NULL,
    
    PRIMARY KEY (user_id, timestamp),
    CONSTRAINT valid_source CHECK (source IN ('gps', 'wifi', 'cell', 'cached'))
);

-- Convert to hypertable for time-series optimization
SELECT create_hypertable('location_history', 'timestamp', 
    chunk_time_interval => INTERVAL '1 day');

-- Indexes
CREATE INDEX idx_location_user_time ON location_history (user_id, timestamp DESC);
CREATE INDEX idx_location_emergency ON location_history (emergency_id, timestamp DESC) 
    WHERE emergency_id IS NOT NULL;

-- Retention policy: 90 days
SELECT add_retention_policy('location_history', INTERVAL '90 days');

-- Compression policy: compress data older than 7 days
ALTER TABLE location_history SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'user_id'
);

SELECT add_compression_policy('location_history', INTERVAL '7 days');
```

**alert_logs table**
```sql
CREATE TABLE alert_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id UUID NOT NULL REFERENCES emergencies(id) ON DELETE CASCADE,
    contact_id UUID NOT NULL REFERENCES trusted_contacts(id) ON DELETE CASCADE,
    channel VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    attempts INTEGER DEFAULT 1,
    sent_at TIMESTAMPTZ,
    delivered_at TIMESTAMPTZ,
    error_message TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_channel CHECK (channel IN ('sms', 'push', 'email')),
    CONSTRAINT valid_status CHECK (status IN ('pending', 'sent', 'delivered', 'failed'))
);

CREATE INDEX idx_alert_logs_emergency ON alert_logs(emergency_id, created_at DESC);
CREATE INDEX idx_alert_logs_status ON alert_logs(status, created_at DESC) 
    WHERE status IN ('pending', 'failed');
```

**recordings table**
```sql
CREATE TABLE recordings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    emergency_id UUID NOT NULL REFERENCES emergencies(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    s3_key VARCHAR(500) NOT NULL,
    s3_bucket VARCHAR(100) NOT NULL,
    duration INTEGER NOT NULL,  -- seconds
    size_bytes BIGINT NOT NULL,
    encryption_key_id VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    retention_until TIMESTAMPTZ NOT NULL,
    deleted_at TIMESTAMPTZ,
    
    CONSTRAINT positive_duration CHECK (duration > 0),
    CONSTRAINT positive_size CHECK (size_bytes > 0)
);

CREATE INDEX idx_recordings_emergency ON recordings(emergency_id);
CREATE INDEX idx_recordings_user ON recordings(user_id, created_at DESC);
CREATE INDEX idx_recordings_retention ON recordings(retention_until) 
    WHERE deleted_at IS NULL;
```

**incidents table**
```sql
CREATE TABLE incidents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type VARCHAR(50) NOT NULL,
    severity INTEGER NOT NULL,
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    description TEXT,
    source VARCHAR(50),  -- 'user_report', 'police_data', 'news'
    verified BOOLEAN DEFAULT FALSE,
    date TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_severity CHECK (severity BETWEEN 1 AND 5)
);

CREATE INDEX idx_incidents_location ON incidents USING GIST (
    ll_to_earth(latitude, longitude)
);
CREATE INDEX idx_incidents_date ON incidents(date DESC);
CREATE INDEX idx_incidents_type ON incidents(type, date DESC);
```

**sessions table**
```sql
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    refresh_token_hash VARCHAR(255) NOT NULL,
    device_id VARCHAR(255),
    device_type VARCHAR(50),
    ip_address INET,
    user_agent TEXT,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    last_used_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_sessions_user ON sessions(user_id, expires_at DESC);
CREATE INDEX idx_sessions_token ON sessions(refresh_token_hash);
CREATE INDEX idx_sessions_expiry ON sessions(expires_at) WHERE expires_at > NOW();
```

**biometric_credentials table**
```sql
CREATE TABLE biometric_credentials (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    device_id VARCHAR(255) NOT NULL,
    public_key TEXT NOT NULL,
    credential_id VARCHAR(500) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    last_used_at TIMESTAMPTZ,
    
    UNIQUE(user_id, device_id)
);

CREATE INDEX idx_biometric_user ON biometric_credentials(user_id);
```

**audit_logs table**
```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50),
    resource_id UUID,
    ip_address INET,
    user_agent TEXT,
    metadata JSONB,
    timestamp TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_user ON audit_logs(user_id, timestamp DESC);
CREATE INDEX idx_audit_action ON audit_logs(action, timestamp DESC);
CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp DESC);

-- Partition by month for performance
CREATE TABLE audit_logs_y2024m01 PARTITION OF audit_logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
-- ... additional partitions
```

### 5.2 Redis Data Structures

**Session Cache**
```
Key: session:{user_id}
Type: Hash
TTL: 24 hours
Fields:
  - access_token: string
  - refresh_token: string
  - expires_at: timestamp
  - device_id: string
```

**Rate Limiting**
```
Key: rate_limit:{user_id}:{endpoint}
Type: String (counter)
TTL: 1 hour
Value: request count
```

**Emergency Alert Queue**
```
Key: alert_queue
Type: List (Bull queue)
Jobs:
  - emergency_id
  - contact_id
  - channel
  - attempt_number
  - scheduled_at
```

**Active Emergency Tracking**
```
Key: emergency:active:{user_id}
Type: Hash
TTL: 2 hours
Fields:
  - emergency_id: uuid
  - status: string
  - started_at: timestamp
  - location: json
```

**WebSocket Connections**
```
Key: ws:connections:{user_id}
Type: Set
TTL: 1 hour
Members: connection_id strings
```

**Location Update Buffer**
```
Key: location:buffer:{user_id}
Type: List
TTL: 5 minutes
Values: JSON location objects (for batch insert)
```

### 5.3 S3 Bucket Structure

**Bucket:** `sheild-recordings-{environment}`

**Folder Structure:**
```
/recordings/
  /{year}/
    /{month}/
      /{day}/
        /{user_id}/
          /{emergency_id}/
            /{recording_id}.enc
```

**Encryption:** Server-side encryption with AWS KMS

**Lifecycle Policy:**
- Transition to Glacier after 7 days
- Delete after 30 days (configurable per user)

**Access Control:**
- Private by default
- Pre-signed URLs for authorized access (24-hour expiry)
- Bucket policy restricts access to application IAM role only

## 6. Security Architecture

### 6.1 Authentication & Authorization

**JWT Token Structure:**

Access Token (short-lived, 1 hour):
```json
{
  "sub": "user_id",
  "type": "access",
  "iat": timestamp,
  "exp": timestamp,
  "roles": ["user"],
  "device_id": "string"
}
```

Refresh Token (long-lived, 30 days):
```json
{
  "sub": "user_id",
  "type": "refresh",
  "iat": timestamp,
  "exp": timestamp,
  "jti": "token_id"
}
```

**Token Security:**
- Signed with RS256 (asymmetric encryption)
- Private key stored in AWS Secrets Manager
- Public key distributed for verification
- Refresh token rotation on use
- Blacklist for revoked tokens (Redis)

**Biometric Authentication Flow:**
```
1. User registers biometric
   ├─> Generate key pair on device
   ├─> Store public key on server
   └─> Store private key in device secure enclave

2. User authenticates
   ├─> Server sends challenge (random nonce)
   ├─> Device signs challenge with private key
   ├─> Server verifies signature with public key
   └─> Issue JWT tokens
```

### 6.2 Data Encryption

**Encryption at Rest:**
- Database: PostgreSQL native encryption (AES-256)
- S3: Server-side encryption with AWS KMS
- Local storage: AES-256 via react-native-aes-crypto
- Sensitive fields: Application-level encryption (safe word, etc.)

**Encryption in Transit:**
- TLS 1.3 for all API communication
- Certificate pinning in mobile app
- WebSocket over TLS (WSS)

**Key Management:**
- Master keys in AWS KMS
- Key rotation every 90 days
- Separate keys per environment (dev, staging, prod)
- Audit logging for all key operations

### 6.3 Privacy & Data Protection

**Data Minimization:**
- Collect only necessary data
- Location history retention: 90 days
- Recording retention: 30 days (user configurable)
- Audit logs retention: 1 year

**User Rights (GDPR/DPDPA Compliance):**
- Right to access: Export all user data
- Right to deletion: Complete data erasure within 24 hours
- Right to portability: JSON export of all data
- Right to rectification: Update personal information

**Data Anonymization:**
- Analytics data anonymized (no PII)
- Incident reports aggregated without user identification
- Location data hashed for safety scoring

**Consent Management:**
- Explicit consent for data collection
- Granular permissions (location, microphone, notifications)
- Opt-in for parental monitoring
- Opt-in for data sharing with authorities

### 6.4 Security Measures

**API Security:**
- Rate limiting (100 requests/minute per user)
- Request validation (JSON schema)
- SQL injection prevention (parameterized queries)
- XSS prevention (input sanitization)
- CSRF protection (SameSite cookies)

**DDoS Protection:**
- AWS WAF with rate-based rules
- CloudFront for traffic distribution
- Auto-scaling to handle traffic spikes
- IP blacklisting for malicious actors

**Monitoring & Alerting:**
- Real-time security event monitoring
- Anomaly detection (unusual login patterns)
- Failed authentication tracking
- Suspicious activity alerts (multiple emergency activations)

**Incident Response:**
- Security incident playbook
- Automated breach detection
- User notification within 72 hours (GDPR requirement)
- Post-incident analysis and remediation

**Penetration Testing:**
- Quarterly security audits
- Automated vulnerability scanning (OWASP ZAP)
- Bug bounty program for responsible disclosure

## 7. Scalability Strategy

### 7.1 Horizontal Scaling

**Application Layer:**
- Stateless microservices (easy to scale)
- Auto-scaling based on CPU/memory metrics
- Target: 70% CPU utilization
- Scale up: Add container when CPU > 80% for 2 minutes
- Scale down: Remove container when CPU < 50% for 5 minutes
- Min instances: 2 (high availability)
- Max instances: 20 (cost control)

**Database Layer:**
- PostgreSQL read replicas (3 replicas)
- Read/write splitting (pgpool-II)
- Connection pooling (PgBouncer)
- Vertical scaling for write master (up to db.r6g.4xlarge)

**Cache Layer:**
- Redis cluster mode (3 shards, 2 replicas each)
- Automatic failover with Redis Sentinel
- Cache-aside pattern for database queries
- Cache hit ratio target: >80%

### 7.2 Load Balancing

**Application Load Balancer:**
- Round-robin distribution
- Health checks every 30 seconds
- Unhealthy threshold: 2 consecutive failures
- Healthy threshold: 2 consecutive successes
- Sticky sessions for WebSocket connections

**Geographic Distribution:**
- Multi-region deployment (Mumbai, Delhi, Bangalore)
- Route 53 latency-based routing
- Regional failover (automatic)
- Cross-region replication for critical data

### 7.3 Caching Strategy

**Cache Layers:**

1. **Client-side cache (Mobile App)**
   - User profile and settings
   - Trusted contacts list
   - Recent location history
   - Route cache (24-hour TTL)

2. **CDN cache (CloudFront)**
   - Static assets (images, fonts)
   - Map tiles
   - API responses for public endpoints

3. **Application cache (Redis)**
   - Session data (1-hour TTL)
   - User settings (1-hour TTL)
   - Route calculations (24-hour TTL)
   - Incident data (1-hour TTL)

4. **Database query cache**
   - Frequently accessed queries
   - Materialized views for analytics

**Cache Invalidation:**
- Write-through for critical data
- TTL-based expiration for non-critical data
- Event-driven invalidation (user updates settings)
- Cache warming for predictable queries

### 7.4 Database Optimization

**Query Optimization:**
- Proper indexing strategy (see schema)
- Query plan analysis (EXPLAIN ANALYZE)
- Slow query logging (>100ms)
- N+1 query prevention (eager loading)

**Partitioning:**
- Time-based partitioning for audit_logs
- Range partitioning for location_history (TimescaleDB chunks)
- Automatic partition management

**Connection Management:**
- Connection pooling (max 100 connections per service)
- Connection timeout: 30 seconds
- Idle connection timeout: 5 minutes
- Prepared statements for frequent queries

### 7.5 Asynchronous Processing

**Message Queue (Bull + Redis):**

Job Types:
1. **Emergency Alert Jobs**
   - Priority: Critical
   - Retry: 5 attempts with exponential backoff
   - Timeout: 30 seconds per attempt

2. **Recording Upload Jobs**
   - Priority: High
   - Retry: 3 attempts
   - Timeout: 5 minutes

3. **Location Batch Insert Jobs**
   - Priority: Medium
   - Retry: 2 attempts
   - Timeout: 1 minute

4. **Analytics Jobs**
   - Priority: Low
   - Retry: 1 attempt
   - Timeout: 10 minutes

**Worker Scaling:**
- Dedicated worker containers for each job type
- Auto-scaling based on queue length
- Scale up: Queue length > 100 jobs
- Scale down: Queue length < 10 jobs

### 7.6 Performance Targets

**API Response Times:**
- Authentication: <200ms (p95)
- Emergency activation: <500ms (p99)
- Location update: <100ms (p95)
- Route recommendation: <2s (p95)
- Voice analysis: <200ms (p95)

**Database Query Times:**
- Simple queries: <10ms (p95)
- Complex queries: <100ms (p95)
- Aggregations: <500ms (p95)

**Throughput:**
- API requests: 10,000 req/sec
- WebSocket connections: 100,000 concurrent
- Location updates: 50,000 updates/sec
- Emergency activations: 1,000/sec

**Availability:**
- Overall system: 99.9% (8.76 hours downtime/year)
- Emergency services: 99.95% (4.38 hours downtime/year)
- Planned maintenance: Monthly, 2 AM - 4 AM IST

## 8. Deployment Architecture

### 8.1 Infrastructure Overview

**AWS Services Used:**
- **Compute**: ECS Fargate (serverless containers)
- **Database**: RDS PostgreSQL with TimescaleDB
- **Cache**: ElastiCache Redis
- **Storage**: S3 for recordings
- **CDN**: CloudFront
- **Load Balancer**: Application Load Balancer
- **DNS**: Route 53
- **Secrets**: Secrets Manager
- **Monitoring**: CloudWatch, X-Ray
- **Logging**: CloudWatch Logs
- **Security**: WAF, Shield, KMS
- **Notifications**: SNS for alerts

**Network Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Route 53 (DNS)                           │
│              sheild.ai, api.sheild.ai                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                  CloudFront (CDN)                           │
│              Static Assets + API Caching                    │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                    AWS WAF                                  │
│         DDoS Protection + Rate Limiting                     │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│         Application Load Balancer (ALB)                     │
│              SSL Termination + Routing                      │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                  │
┌───────▼────────┐              ┌─────────▼────────┐
│   Public       │              │   Public         │
│   Subnet       │              │   Subnet         │
│   (AZ-1)       │              │   (AZ-2)         │
│                │              │                  │
│ ┌────────────┐ │              │ ┌────────────┐  │
│ │ ECS Tasks  │ │              │ │ ECS Tasks  │  │
│ │ (Fargate)  │ │              │ │ (Fargate)  │  │
│ └────────────┘ │              │ └────────────┘  │
└───────┬────────┘              └─────────┬────────┘
        │                                  │
        └────────────────┬─────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                  │
┌───────▼────────┐              ┌─────────▼────────┐
│   Private      │              │   Private        │
│   Subnet       │              │   Subnet         │
│   (AZ-1)       │              │   (AZ-2)         │
│                │              │                  │
│ ┌────────────┐ │              │ ┌────────────┐  │
│ │ RDS        │ │              │ │ RDS        │  │
│ │ Primary    │◄┼──────────────┼─┤ Replica    │  │
│ └────────────┘ │              │ └────────────┘  │
│                │              │                  │
│ ┌────────────┐ │              │ ┌────────────┐  │
│ │ ElastiCache│ │              │ │ ElastiCache│  │
│ │ Redis      │◄┼──────────────┼─┤ Redis      │  │
│ └────────────┘ │              │ └────────────┘  │
└────────────────┘              └──────────────────┘
```

**VPC Configuration:**
- CIDR: 10.0.0.0/16
- Public subnets: 10.0.1.0/24, 10.0.2.0/24
- Private subnets: 10.0.10.0/24, 10.0.11.0/24
- NAT Gateway in each AZ for outbound traffic
- VPC Flow Logs enabled for security monitoring

### 8.2 Container Architecture

**ECS Task Definitions:**

API Gateway Service:
```yaml
family: sheild-api-gateway
cpu: 1024  # 1 vCPU
memory: 2048  # 2 GB
containers:
  - name: api-gateway
    image: sheild/api-gateway:latest
    portMappings:
      - containerPort: 3000
        protocol: tcp
    environment:
      - NODE_ENV=production
      - PORT=3000
    secrets:
      - name: DATABASE_URL
        valueFrom: arn:aws:secretsmanager:...
      - name: JWT_PRIVATE_KEY
        valueFrom: arn:aws:secretsmanager:...
    healthCheck:
      command: ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"]
      interval: 30
      timeout: 5
      retries: 3
    logging:
      logDriver: awslogs
      options:
        awslogs-group: /ecs/sheild-api-gateway
        awslogs-region: ap-south-1
        awslogs-stream-prefix: ecs
```

AI/ML Service:
```yaml
family: sheild-ai-service
cpu: 2048  # 2 vCPU
memory: 4096  # 4 GB
containers:
  - name: ai-service
    image: sheild/ai-service:latest
    portMappings:
      - containerPort: 8000
        protocol: tcp
    environment:
      - PYTHON_ENV=production
      - MODEL_PATH=/models
      - TORCH_SERVE_PORT=8000
    secrets:
      - name: AWS_ACCESS_KEY_ID
        valueFrom: arn:aws:secretsmanager:...
    volumes:
      - name: models
        host:
          sourcePath: /mnt/efs/models
    resourceRequirements:
      - type: GPU
        value: 1  # NVIDIA T4
```

**Service Auto-Scaling:**
```yaml
service: sheild-api-gateway
desiredCount: 2
minCount: 2
maxCount: 20
scalingPolicies:
  - type: TargetTrackingScaling
    targetValue: 70
    metric: CPUUtilization
  - type: TargetTrackingScaling
    targetValue: 70
    metric: MemoryUtilization
  - type: TargetTrackingScaling
    targetValue: 1000
    metric: RequestCountPerTarget
```

### 8.3 CI/CD Pipeline

**GitHub Actions Workflow:**

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run unit tests
        run: npm test
      
      - name: Run integration tests
        run: npm run test:integration
      
      - name: Run security scan
        run: npm audit
      
      - name: Run linting
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build and push Docker image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/sheild-api:$IMAGE_TAG .
          docker push $ECR_REGISTRY/sheild-api:$IMAGE_TAG

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster sheild-production \
            --service sheild-api-gateway \
            --force-new-deployment
      
      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster sheild-production \
            --services sheild-api-gateway
      
      - name: Run smoke tests
        run: npm run test:smoke

  rollback:
    needs: deploy
    runs-on: ubuntu-latest
    if: failure()
    steps:
      - name: Rollback deployment
        run: |
          aws ecs update-service \
            --cluster sheild-production \
            --service sheild-api-gateway \
            --task-definition sheild-api-gateway:previous
```

**Deployment Strategy:**
- Blue-green deployment for zero downtime
- Canary releases (10% → 50% → 100%)
- Automated rollback on health check failures
- Database migrations run before deployment
- Feature flags for gradual rollout

### 8.4 Monitoring & Observability

**CloudWatch Metrics:**

Application Metrics:
- Request count and latency (p50, p95, p99)
- Error rate (4xx, 5xx)
- Emergency activation rate
- WebSocket connection count
- Queue length and processing time

Infrastructure Metrics:
- CPU and memory utilization
- Network throughput
- Disk I/O
- Database connections
- Cache hit ratio

Business Metrics:
- Active users
- Emergency activations per hour
- Alert delivery success rate
- Average response time
- User retention

**CloudWatch Alarms:**

Critical Alarms (PagerDuty):
- API error rate > 5% for 5 minutes
- Emergency service unavailable
- Database connection failures
- High latency (p99 > 5s)

Warning Alarms (Slack):
- CPU utilization > 80% for 10 minutes
- Memory utilization > 85%
- Disk space < 20%
- Cache hit ratio < 70%

**Distributed Tracing (AWS X-Ray):**
- End-to-end request tracing
- Service dependency mapping
- Performance bottleneck identification
- Error root cause analysis

**Logging Strategy:**

Log Levels:
- ERROR: Application errors, exceptions
- WARN: Degraded performance, retries
- INFO: Important business events (emergency activation)
- DEBUG: Detailed debugging information (dev/staging only)

Log Aggregation:
- Centralized logging with ELK Stack
- Structured JSON logs
- Correlation IDs for request tracing
- Log retention: 30 days (hot), 1 year (cold)

**Dashboards:**

1. **Operations Dashboard**
   - System health overview
   - Active incidents
   - Service status
   - Recent deployments

2. **Performance Dashboard**
   - API latency trends
   - Database query performance
   - Cache performance
   - Error rates

3. **Business Dashboard**
   - User growth
   - Emergency activations
   - Feature usage
   - Geographic distribution

### 8.5 Disaster Recovery

**Backup Strategy:**

Database Backups:
- Automated daily snapshots (retained 30 days)
- Point-in-time recovery (5-minute granularity)
- Cross-region backup replication
- Monthly backup testing

S3 Backups:
- Versioning enabled
- Cross-region replication
- Lifecycle policies for cost optimization

**Recovery Objectives:**
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 5 minutes

**Disaster Recovery Plan:**

1. **Detection** (0-5 minutes)
   - Automated monitoring detects outage
   - PagerDuty alerts on-call engineer
   - Incident commander assigned

2. **Assessment** (5-15 minutes)
   - Determine scope and impact
   - Identify root cause
   - Decide on recovery strategy

3. **Recovery** (15-60 minutes)
   - Failover to backup region (if needed)
   - Restore from latest backup
   - Verify data integrity
   - Resume services

4. **Verification** (60-90 minutes)
   - Run smoke tests
   - Monitor error rates
   - Verify user access
   - Communicate status to users

5. **Post-Mortem** (within 48 hours)
   - Document incident timeline
   - Identify preventive measures
   - Update runbooks
   - Implement improvements

## 9. Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### 9.1 Voice Stress Detection Properties

Property 1: Stress level bounds
*For any* audio input processed by the Voice_Analyzer, the computed Stress_Level should be between 0 and 100 inclusive
**Validates: Requirements 1.1**

Property 2: Temporal consistency for distress classification
*For any* sequence of stress level measurements, if the stress level exceeds the configured threshold for 3 consecutive seconds, the situation should be classified as distressed
**Validates: Requirements 1.2**

Property 3: Emergency trigger timing
*For any* distressed situation classification, the Emergency_System should be triggered within 500 milliseconds
**Validates: Requirements 1.3**

Property 4: Noise filtering activation
*For any* audio input where background noise exceeds 80 decibels, noise filtering should be applied before stress analysis
**Validates: Requirements 1.4**

Property 5: Audio sampling rate
*For any* audio sample processed by the Voice_Analyzer, the sampling rate should be at least 16kHz
**Validates: Requirements 1.5**

### 9.2 Safe Word Detection Properties

Property 6: Safe word activation timing
*For any* detected Safe_Word utterance, Emergency_Mode should be activated within 1 second
**Validates: Requirements 2.1**

Property 7: Safe word bypasses stress verification
*For any* Emergency_Mode activation triggered by Safe_Word detection, stress level verification should be bypassed
**Validates: Requirements 2.2**

Property 8: Safe word length validation
*For any* safe word configuration attempt, the system should accept safe words of 2 to 4 words and reject all others
**Validates: Requirements 2.3**

Property 9: Haptic feedback on safe word
*For any* Safe_Word detection event, haptic feedback should be triggered
**Validates: Requirements 2.4**

Property 10: Safe word recognition accuracy
*For any* set of safe word utterances at different speaking speeds and volumes, the recognition accuracy should be at least 95%
**Validates: Requirements 2.5**

### 9.3 Location Tracking Properties

Property 11: Emergency location update frequency
*For any* active Emergency_Mode session, GPS coordinates should be transmitted every 10 seconds
**Validates: Requirements 3.1**

Property 12: Fallback positioning
*For any* location request when GPS signal is unavailable, the system should use cell tower triangulation or WiFi positioning as fallback
**Validates: Requirements 3.2**

Property 13: Location accuracy in urban areas
*For any* location transmitted in urban areas, the accuracy should be at least 20 meters
**Validates: Requirements 3.3**

Property 14: Location data completeness
*For any* location update transmitted, it should include timestamp and accuracy radius
**Validates: Requirements 3.4**

Property 15: Tracking duration
*For any* Emergency_Mode session, location tracking should continue until manually deactivated or 2 hours elapse, whichever comes first
**Validates: Requirements 3.5**

### 9.4 Emergency Alert Properties

Property 16: Alert dispatch timing
*For any* Emergency_Mode activation, alerts should be sent to all configured Trusted_Contacts within 5 seconds
**Validates: Requirements 4.1**

Property 17: Alert package completeness
*For any* alert sent, the Alert_Package should include current GPS coordinates, timestamp, and emergency status
**Validates: Requirements 4.2**

Property 18: Multi-channel alert delivery
*For any* Trusted_Contact, alerts should be sent via both SMS and push notification channels simultaneously
**Validates: Requirements 4.3**

Property 19: Tracking link in alerts
*For any* alert sent to a Trusted_Contact, it should include a direct link to view live location tracking
**Validates: Requirements 4.4**

Property 20: Alert retry logic
*For any* failed alert delivery, the system should retry transmission every 30 seconds for up to 5 attempts
**Validates: Requirements 4.5**

Property 21: Trusted contacts capacity
*For any* user, the system should support configuration of at least 5 Trusted_Contacts
**Validates: Requirements 4.6**

### 9.5 Route Advisor Properties

Property 22: Multiple route analysis
*For any* route guidance request, the Route_Advisor should analyze and return multiple route options with safety criteria
**Validates: Requirements 5.1**

Property 23: Safety feature prioritization
*For any* two routes where one has more street lighting, police stations, hospitals, or high foot traffic, that route should receive a higher safety score
**Validates: Requirements 5.2**

Property 24: Safety score factors
*For any* route safety score calculation, it should be based on historical incident data, lighting conditions, and population density
**Validates: Requirements 5.3**

Property 25: Safety score display
*For any* route recommendation, the safety score should be displayed to the user
**Validates: Requirements 5.4**

Property 26: Night-time weighting adjustment
*For any* route request between 8 PM and 6 AM, the weighting for lighting and population density factors should be increased compared to daytime requests
**Validates: Requirements 5.5**

Property 27: Route update frequency
*For any* active navigation session, route recommendations should be updated every 2 minutes
**Validates: Requirements 5.6**

### 9.6 Recording Properties

Property 28: Recording start timing
*For any* Emergency_Mode activation, audio recording should begin within 2 seconds
**Validates: Requirements 6.1**

Property 29: Recording sampling rate
*For any* audio recording, the sampling rate should be at least 44.1kHz
**Validates: Requirements 6.2**

Property 30: Continuous recording
*For any* Emergency_Mode session, audio recording should continue until Emergency_Mode is deactivated or storage limit is reached
**Validates: Requirements 6.3**

Property 31: Recording encryption
*For any* audio recording, the data should be encrypted using AES-256 encryption
**Validates: Requirements 6.4**

Property 32: Recording upload timing
*For any* Emergency_Mode termination, the encrypted recording should be uploaded to secure cloud storage within 60 seconds
**Validates: Requirements 6.5**

Property 33: Offline recording and sync
*For any* recording created when network connectivity is unavailable, it should be stored locally and uploaded when connection is restored
**Validates: Requirements 6.6**

Property 34: Recording retention
*For any* recording, it should be retained for at least 30 days before automatic deletion
**Validates: Requirements 6.7**

### 9.7 User Configuration Properties

Property 35: Trusted contact CRUD operations
*For any* user, they should be able to add, edit, and remove Trusted_Contacts with name, phone number, and relationship
**Validates: Requirements 7.1**

Property 36: Sensitivity configuration
*For any* user, they should be able to configure stress detection sensitivity to Low, Medium, or High levels
**Validates: Requirements 7.2**

Property 37: Emergency feature prerequisite
*For any* user without at least one configured Trusted_Contact, emergency features should be disabled
**Validates: Requirements 7.4**

Property 38: Parental monitoring access
*For any* user with parental monitoring enabled, parents should have access to location history and alert logs
**Validates: Requirements 7.5**

Property 39: Test alert isolation
*For any* test emergency alert, it should not trigger actual notifications to Trusted_Contacts
**Validates: Requirements 7.6**

### 9.8 Security and Privacy Properties

Property 40: Location data encryption in transit
*For any* location data transmission, it should use TLS 1.3 or higher
**Validates: Requirements 8.1**

Property 41: Recording storage encryption
*For any* stored audio recording, it should be encrypted using AES-256
**Validates: Requirements 8.2**

Property 42: Authentication requirement
*For any* application access attempt, it should require either biometric authentication or a 6-digit PIN
**Validates: Requirements 8.3**

Property 43: Account deletion timing
*For any* user account deletion, all associated location history and recordings should be permanently deleted within 24 hours
**Validates: Requirements 8.4**

Property 44: Audit logging
*For any* access to user data, the system should log the event with timestamp and accessor identity
**Validates: Requirements 8.6**

### 9.9 Battery and Performance Properties

Property 45: Battery consumption limit
*For any* one-hour period while running in background mode, the app should consume less than 5% of battery capacity
**Validates: Requirements 9.1**

Property 46: Background voice monitoring
*For any* device state where the screen is locked, voice monitoring should continue operating
**Validates: Requirements 9.2**

Property 47: Low battery GPS adaptation
*For any* device state where battery level is below 15%, GPS update frequency should be reduced to every 30 seconds
**Validates: Requirements 9.3**

Property 48: Critical battery alert
*For any* device state where battery level drops below 5%, a low battery alert with last known location should be sent to all Trusted_Contacts
**Validates: Requirements 9.4**

Property 49: Process resilience
*For any* app process termination by the operating system, voice monitoring should automatically restart
**Validates: Requirements 9.5**

### 9.10 Offline Functionality Properties

Property 50: Offline core features
*For any* period when network connectivity is unavailable, voice stress detection and Emergency_Mode activation should continue functioning
**Validates: Requirements 10.1**

Property 51: Offline alert queuing
*For any* Emergency_Mode activation while offline, alerts should be queued for transmission when connectivity is restored
**Validates: Requirements 10.2**

Property 52: Local recording capacity
*For any* offline period, the Recording_Module should be able to store at least 1 hour of audio recordings locally
**Validates: Requirements 10.3**

Property 53: SMS without data
*For any* SMS alert, it should be sent via cellular network even when data connectivity is unavailable
**Validates: Requirements 10.4**

Property 54: Sync timing after reconnection
*For any* connectivity restoration after an offline period, all queued alerts and recordings should be synchronized within 2 minutes
**Validates: Requirements 10.5**

### 9.11 False Positive Management Properties

Property 55: Cancellation window
*For any* Emergency_Mode activation (except Safe_Word triggers), a cancellation prompt should be displayed for 15 seconds before sending alerts
**Validates: Requirements 11.1**

Property 56: Cancellation effectiveness
*For any* false alarm cancelled within the 15-second window, alert transmission should be aborted
**Validates: Requirements 11.2**

Property 57: Safe word bypasses cancellation
*For any* Emergency_Mode triggered by Safe_Word, the cancellation prompt should be skipped and alerts sent immediately
**Validates: Requirements 11.3**

Property 58: False alarm logging
*For any* cancelled false alarm, the incident should be logged for sensitivity adjustment recommendations
**Validates: Requirements 11.4**

Property 59: Safe message after cancellation
*For any* cancelled false alarm, the user should be able to send a follow-up "I am safe" message to all Trusted_Contacts
**Validates: Requirements 11.5**

### 9.12 Multi-Language Properties

Property 60: Language support
*For any* user interface element, it should be available in English, Hindi, Tamil, Telugu, Bengali, Marathi, and Gujarati
**Validates: Requirements 12.1**

Property 61: Multi-language safe word recognition
*For any* Safe_Word spoken in any of the supported languages, it should be recognized by the Voice_Analyzer
**Validates: Requirements 12.2**

Property 62: Per-contact language preferences
*For any* SMS alert sent to a Trusted_Contact, it should be composed in the language configured by that contact
**Validates: Requirements 12.4**

Property 63: Language preference flexibility
*For any* user, they should be able to change their language preference at any time in settings
**Validates: Requirements 12.5**

## 10. Error Handling

### 10.1 Error Categories

**Critical Errors (Require immediate action):**
- Emergency alert delivery failure
- Location tracking failure during emergency
- Recording upload failure
- Authentication system failure
- Database connection loss

**Recoverable Errors (Automatic retry):**
- Temporary network connectivity loss
- API rate limiting
- Transient database errors
- SMS delivery failure (with retry)
- Audio processing timeout

**User Errors (User notification required):**
- Invalid safe word configuration
- Insufficient storage space
- Permission denied (GPS, microphone)
- Invalid trusted contact phone number
- Biometric authentication failure

**System Errors (Logging and monitoring):**
- Unexpected exceptions
- Memory leaks
- Performance degradation
- Third-party service failures

### 10.2 Error Handling Strategies

**Emergency Alert Failures:**
```python
async def handle_alert_failure(
    emergency_id: str,
    contact: TrustedContact,
    error: Exception
) -> None:
    """
    Handle alert delivery failure with escalation
    """
    # Log the failure
    await log_alert_failure(emergency_id, contact.id, error)
    
    # Queue for retry
    await queue_alert_retry(emergency_id, contact.id)
    
    # If all retries exhausted, escalate
    if await get_retry_count(emergency_id, contact.id) >= 5:
        # Notify user of delivery failure
        await notify_user_alert_failed(emergency_id, contact)
        
        # Try alternative contact methods
        await try_alternative_channels(emergency_id, contact)
        
        # Alert system administrators
        await alert_admins_critical_failure(emergency_id)
```

**Location Tracking Failures:**
```python
async def handle_location_failure(user_id: str) -> Location:
    """
    Handle GPS failure with fallback strategies
    """
    try:
        # Try GPS
        return await get_gps_location()
    except GPSUnavailableError:
        try:
            # Fallback to WiFi positioning
            return await get_wifi_location()
        except WiFiUnavailableError:
            try:
                # Fallback to cell tower
                return await get_cell_tower_location()
            except CellTowerError:
                # Use last known location
                last_location = await get_last_known_location(user_id)
                
                # Notify user of degraded accuracy
                await notify_user_location_degraded(user_id)
                
                return last_location
```

**Network Connectivity Loss:**
```python
class OfflineQueueManager:
    """
    Manages queuing of operations during offline periods
    """
    
    async def queue_operation(
        self,
        operation_type: str,
        data: dict
    ) -> None:
        """
        Queue operation for later execution
        """
        # Store in local SQLite
        await self.local_db.insert({
            "type": operation_type,
            "data": data,
            "timestamp": datetime.now(),
            "retry_count": 0
        })
        
        # Monitor for connectivity restoration
        self.connectivity_monitor.on_restored(
            self.process_queued_operations
        )
    
    async def process_queued_operations(self) -> None:
        """
        Process all queued operations when connectivity restored
        """
        operations = await self.local_db.get_pending_operations()
        
        for op in operations:
            try:
                await self.execute_operation(op)
                await self.local_db.mark_completed(op.id)
            except Exception as e:
                await self.handle_operation_failure(op, e)
```

**Audio Processing Errors:**
```python
async def handle_audio_processing_error(
    audio_chunk: bytes,
    error: Exception
) -> StressLevel:
    """
    Handle audio processing failures gracefully
    """
    if isinstance(error, AudioQualityError):
        # Audio quality insufficient
        await log_warning("Audio quality insufficient", error)
        return StressLevel(value=0, confidence=0.0)
    
    elif isinstance(error, ProcessingTimeoutError):
        # Processing took too long
        await log_error("Audio processing timeout", error)
        # Use previous stress level
        return await get_last_stress_level()
    
    elif isinstance(error, ModelInferenceError):
        # ML model failure
        await log_critical("Model inference failed", error)
        await alert_admins_model_failure()
        # Fallback to safe word detection only
        return await detect_safe_word_only(audio_chunk)
    
    else:
        # Unexpected error
        await log_critical("Unexpected audio processing error", error)
        raise
```

### 10.3 Error Response Formats

**API Error Response:**
```json
{
  "error": {
    "code": "EMERGENCY_ALERT_FAILED",
    "message": "Failed to send emergency alert to contact",
    "details": {
      "contact_id": "uuid",
      "reason": "SMS delivery failed",
      "retry_count": 3
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "req_abc123"
  }
}
```

**Error Codes:**
- `AUTH_INVALID_CREDENTIALS`: Invalid login credentials
- `AUTH_TOKEN_EXPIRED`: JWT token expired
- `AUTH_INSUFFICIENT_PERMISSIONS`: User lacks required permissions
- `VALIDATION_INVALID_INPUT`: Request validation failed
- `EMERGENCY_ALERT_FAILED`: Emergency alert delivery failed
- `LOCATION_UNAVAILABLE`: Location services unavailable
- `RECORDING_UPLOAD_FAILED`: Recording upload failed
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_SERVER_ERROR`: Unexpected server error
- `SERVICE_UNAVAILABLE`: Service temporarily unavailable

## 11. Testing Strategy

### 11.1 Testing Approach

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for comprehensive coverage:

**Unit Tests:**
- Specific examples and edge cases
- Integration points between components
- Error conditions and exception handling
- UI interactions and user flows
- API endpoint behavior

**Property-Based Tests:**
- Universal properties across all inputs
- Comprehensive input coverage through randomization
- Stress testing with generated data
- Boundary condition exploration
- Invariant verification

Together, unit tests catch concrete bugs while property tests verify general correctness across the input space.

### 11.2 Property-Based Testing Configuration

**Testing Library:** fast-check (JavaScript/TypeScript) for mobile app, Hypothesis (Python) for backend services

**Test Configuration:**
- Minimum 100 iterations per property test
- Seed-based reproducibility for failed tests
- Shrinking enabled for minimal failing examples
- Timeout: 30 seconds per property test

**Property Test Tagging:**
Each property-based test must reference its design document property:
```javascript
// Feature: sheild-ai-safety-app, Property 1: Stress level bounds
test('stress level should be between 0 and 100', () => {
  fc.assert(
    fc.property(fc.audioSample(), (audio) => {
      const stressLevel = voiceAnalyzer.computeStressLevel(audio);
      return stressLevel >= 0 && stressLevel <= 100;
    }),
    { numRuns: 100 }
  );
});
```

### 11.3 Test Coverage Requirements

**Code Coverage Targets:**
- Overall: 80% minimum
- Critical paths (emergency, alerts): 95% minimum
- Error handling: 90% minimum
- UI components: 70% minimum

**Test Types Distribution:**
- Unit tests: 60%
- Integration tests: 25%
- Property-based tests: 10%
- End-to-end tests: 5%

### 11.4 Testing Environments

**Development:**
- Local testing with mocked services
- SQLite for database
- Mock SMS and push notification services
- Synthetic audio samples

**Staging:**
- Full AWS infrastructure (scaled down)
- Real PostgreSQL and Redis
- Twilio test credentials
- Real device testing

**Production:**
- Canary deployments with 10% traffic
- Synthetic monitoring
- Real user monitoring (RUM)
- A/B testing for new features

### 11.5 Continuous Testing

**Pre-commit:**
- Linting and formatting
- Unit tests for changed files
- Type checking

**Pull Request:**
- Full unit test suite
- Integration tests
- Property-based tests
- Code coverage report
- Security scanning

**Pre-deployment:**
- Full test suite
- Load testing
- Security penetration testing
- Smoke tests

**Post-deployment:**
- Smoke tests in production
- Synthetic monitoring
- Performance monitoring
- Error rate monitoring

## 12. Operational Considerations

### 12.1 Monitoring and Alerting

**Key Metrics:**
- Emergency activation rate
- Alert delivery success rate
- Average response time
- Error rate by service
- User retention and engagement

**Alert Thresholds:**
- Critical: Emergency service unavailable, alert delivery failure rate >10%
- Warning: API latency >2s, error rate >5%, CPU >80%
- Info: Deployment completed, scaling event, configuration change

### 12.2 Capacity Planning

**Growth Projections:**
- Year 1: 100,000 users
- Year 2: 500,000 users
- Year 3: 2,000,000 users

**Resource Scaling:**
- Database: Vertical scaling + read replicas
- Application: Horizontal scaling with auto-scaling
- Storage: S3 with lifecycle policies
- Cache: Redis cluster expansion

### 12.3 Cost Optimization

**Strategies:**
- Reserved instances for baseline capacity
- Spot instances for batch processing
- S3 lifecycle policies (Glacier for old recordings)
- CloudFront caching for static assets
- Database query optimization
- Compression for time-series data

**Estimated Monthly Costs (100K users):**
- Compute (ECS): $2,000
- Database (RDS): $1,500
- Cache (Redis): $500
- Storage (S3): $300
- Data transfer: $800
- Third-party services (Twilio, FCM): $1,000
- Total: ~$6,100/month

### 12.4 Compliance and Regulations

**Data Protection:**
- GDPR compliance (EU users)
- DPDPA compliance (India)
- Data localization requirements
- User consent management
- Right to deletion

**Security Standards:**
- ISO 27001 certification
- SOC 2 Type II compliance
- Regular security audits
- Penetration testing
- Bug bounty program

**Accessibility:**
- WCAG 2.1 Level AA compliance
- Screen reader support
- Voice control support
- High contrast mode
- Adjustable font sizes

## 13. Future Enhancements

### 13.1 Planned Features

**Phase 2 (6 months):**
- Wearable device integration (smartwatch)
- Community safety network (nearby users)
- AI-powered threat prediction
- Integration with local police APIs

**Phase 3 (12 months):**
- Video recording during emergencies
- Facial recognition for threat detection
- Crowd-sourced danger zone mapping
- Multi-user group safety features

**Phase 4 (18 months):**
- International expansion
- Integration with ride-sharing apps
- Smart home integration
- Advanced analytics dashboard

### 13.2 Technical Debt

**Known Limitations:**
- Voice stress detection accuracy in noisy environments
- Battery consumption on older devices
- Limited offline functionality
- Single-region deployment initially

**Planned Improvements:**
- Enhanced noise cancellation algorithms
- Battery optimization for background services
- Expanded offline capabilities
- Multi-region deployment

## 14. Conclusion

This design document provides a comprehensive, production-ready architecture for the SHEild AI Safety Application. The system is designed with scalability, reliability, and security as core principles, ensuring that users receive immediate protection during emergencies while maintaining their privacy and data security.

The microservices architecture enables independent scaling and deployment of components, while the dual testing approach (unit + property-based tests) ensures correctness across all scenarios. The deployment strategy with auto-scaling, multi-region support, and comprehensive monitoring provides the foundation for a highly available safety system.

Key design decisions prioritize user safety:
- Sub-second emergency detection and activation
- Multi-channel alert delivery with retry logic
- Offline functionality for core features
- End-to-end encryption for all sensitive data
- Battery-optimized background operation

The system is ready for implementation following the task breakdown in the implementation plan, with clear requirements traceability and testable correctness properties guiding development.
