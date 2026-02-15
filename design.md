# Design Document: GramaNetra AI

## Overview

GramaNetra AI is a distributed, offline-first coordination system designed for rural agricultural communities. The system architecture follows a hub-and-spoke model where each village operates a local server (the "hub") that maintains a digital twin of the village, while individual farmers access the system through mobile devices or voice-enabled kiosks (the "spokes").

The design prioritizes:
- **Offline-first operation**: All critical functions work without internet connectivity
- **Voice-first interaction**: Primary interface is voice-based in local languages
- **Coordination over optimization**: Focus on coordinating farmer decisions rather than imposing optimal solutions
- **Data sovereignty**: Village data remains local, with optional cloud sync for backup and analytics

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Village Local Server"
        DT[Digital Twin Engine]
        CS[Coordination Service]
        VS[Voice Service]
        SE[Sync Engine]
        DB[(Local Database)]
    end
    
    subgraph "Farmer Devices"
        MA[Mobile App]
        VK[Voice Kiosk]
    end
    
    subgraph "External Services"
        WS[Weather Service]
        MS[Market Service]
        CS_Cloud[Cloud Sync]
    end
    
    MA --> VS
    VK --> VS
    VS --> CS
    CS --> DT
    DT --> DB
    SE --> DB
    SE -.sync.-> CS_Cloud
    SE -.fetch.-> WS
    SE -.fetch.-> MS
```

### Component Responsibilities

**Digital Twin Engine**
- Maintains the village data model (crops, water, weather, market)
- Validates and stores incoming data updates
- Provides query interface for historical and current data
- Runs predictive models for crop growth, water usage, and market trends

**Coordination Service**
- Processes farmer requests for irrigation, harvesting, and resources
- Detects conflicts and generates coordination plans
- Implements scheduling algorithms for resource allocation
- Manages notification delivery to affected farmers

**Voice Service**
- Handles speech-to-text conversion in local languages
- Processes natural language queries and commands
- Generates text-to-speech responses
- Maintains conversation context for multi-turn interactions

**Sync Engine**
- Manages offline queue for pending updates
- Synchronizes data with cloud when connectivity available
- Resolves conflicts using timestamp and priority rules
- Fetches weather and market data from external services

**Local Database**
- Stores digital twin data (crops, water, weather, market)
- Stores farmer profiles and preferences
- Stores coordination plans and schedules
- Stores audit logs and system metrics

## Data Models

### Digital Twin Schema

```
Village {
  id: string
  name: string
  location: GeoCoordinates
  timezone: string
  created_at: timestamp
  updated_at: timestamp
}

Field {
  id: string
  village_id: string
  farmer_id: string
  location: GeoCoordinates
  area_hectares: float
  soil_type: string
  irrigation_method: enum[drip, sprinkler, flood]
}

Crop {
  id: string
  field_id: string
  crop_type: string
  variety: string
  planting_date: date
  expected_harvest_date: date
  growth_stage: enum[planted, germination, vegetative, flowering, maturity]
  health_status: enum[healthy, stressed, diseased]
  created_at: timestamp
  updated_at: timestamp
}

WaterResource {
  id: string
  village_id: string
  resource_type: enum[reservoir, borewell, canal]
  capacity_liters: float
  current_level_liters: float
  quality_metrics: json
  measured_at: timestamp
}

WeatherData {
  id: string
  village_id: string
  temperature_celsius: float
  humidity_percent: float
  rainfall_mm: float
  wind_speed_kmh: float
  forecast_days: int
  recorded_at: timestamp
}

MarketData {
  id: string
  crop_type: string
  market_location: string
  price_per_kg: float
  demand_level: enum[low, medium, high]
  supply_level: enum[low, medium, high]
  recorded_at: timestamp
}
```

### Coordination Schema

```
IrrigationSchedule {
  id: string
  village_id: string
  schedule_date: date
  created_at: timestamp
  status: enum[draft, active, completed]
}

IrrigationSlot {
  id: string
  schedule_id: string
  farmer_id: string
  field_id: string
  start_time: datetime
  duration_minutes: int
  water_allocation_liters: float
  electricity_allocation_kwh: float
  status: enum[pending, confirmed, completed, cancelled]
}

HarvestPlan {
  id: string
  village_id: string
  crop_type: string
  created_at: timestamp
  updated_at: timestamp
}

HarvestSlot {
  id: string
  plan_id: string
  farmer_id: string
  field_id: string
  recommended_date: date
  expected_quantity_kg: float
  expected_price_per_kg: float
  status: enum[recommended, accepted, rejected, completed]
}

ResourceAllocation {
  id: string
  village_id: string
  resource_type: enum[water, electricity]
  allocation_date: date
  total_available: float
  total_allocated: float
  allocations: json  // farmer_id -> allocated_amount
}
```

### User Schema

```
Farmer {
  id: string
  village_id: string
  name: string
  phone_number: string
  preferred_language: string
  fields: [string]  // field_ids
  notification_preferences: json
  created_at: timestamp
}

Coordinator {
  id: string
  village_id: string
  name: string
  phone_number: string
  permissions: [string]
  created_at: timestamp
}
```

## Components and Interfaces

### Digital Twin Engine

**Interface:**
```
class DigitalTwinEngine {
  // Data ingestion
  addCropData(field_id, crop_data) -> Result<crop_id>
  updateWaterLevel(resource_id, level, quality) -> Result<void>
  addWeatherData(weather_data) -> Result<void>
  addMarketData(market_data) -> Result<void>
  
  // Queries
  getVillageSnapshot() -> VillageSnapshot
  getCropsByStatus(status) -> [Crop]
  getWaterAvailability() -> WaterAvailability
  getWeatherForecast(days) -> WeatherForecast
  getMarketPrices(crop_type) -> [MarketData]
  
  // Predictions
  predictHarvestDate(crop_id) -> date
  predictWaterDemand(date) -> float
  predictMarketPrice(crop_type, date) -> float
  
  // Validation
  validateCropData(crop_data) -> Result<void>
  validateWaterData(water_data) -> Result<void>
}
```

**Implementation Notes:**
- Uses time-series database for efficient historical queries
- Implements caching layer for frequently accessed data
- Runs prediction models asynchronously to avoid blocking operations
- Validates all data against schema before storage

### Coordination Service

**Interface:**
```
class CoordinationService {
  // Irrigation coordination
  requestIrrigation(farmer_id, field_id, preferred_time) -> Result<request_id>
  generateIrrigationSchedule(date) -> Result<schedule_id>
  getIrrigationSlot(farmer_id, date) -> Option<IrrigationSlot>
  confirmIrrigationSlot(slot_id) -> Result<void>
  rescheduleIrrigation(slot_id, new_time) -> Result<void>
  
  // Harvest coordination
  generateHarvestPlan(crop_type) -> Result<plan_id>
  getHarvestRecommendation(farmer_id, field_id) -> Option<HarvestSlot>
  acceptHarvestRecommendation(slot_id) -> Result<void>
  updateHarvestPlan(plan_id, modifications) -> Result<void>
  
  // Resource management
  allocateResources(date) -> Result<allocation_id>
  checkResourceAvailability(resource_type, amount, time) -> bool
  getResourceUsage(farmer_id, date_range) -> ResourceUsage
  
  // Conflict resolution
  detectConflicts(requests) -> [Conflict]
  proposeResolution(conflict_id) -> ResolutionPlan
  applyResolution(resolution_id) -> Result<void>
}
```

**Scheduling Algorithms:**

*Irrigation Scheduling:*
1. Collect all irrigation requests for the target date
2. Calculate total water and electricity demand
3. If demand exceeds capacity, prioritize by:
   - Crop criticality (growth stage)
   - Days since last irrigation
   - Field size (smaller fields get priority for fairness)
4. Assign time slots to minimize peak electricity usage
5. Ensure minimum gap between slots for system recovery

*Harvest Scheduling:*
1. Identify all crops approaching maturity
2. Predict harvest dates based on growth models
3. Query market data for price trends
4. Stagger harvest dates to avoid oversupply
5. Consider storage and transportation constraints
6. Generate recommendations with expected prices

### Voice Service

**Interface:**
```
class VoiceService {
  // Speech processing
  transcribe(audio_data, language) -> Result<text>
  synthesize(text, language, voice_profile) -> Result<audio_data>
  
  // Natural language understanding
  parseIntent(text, context) -> Intent
  extractEntities(text) -> [Entity]
  
  // Conversation management
  startConversation(farmer_id, language) -> conversation_id
  processUtterance(conversation_id, text) -> Response
  endConversation(conversation_id) -> void
  
  // Supported intents
  // - check_irrigation_schedule
  // - request_irrigation
  // - check_harvest_recommendation
  // - check_water_level
  // - check_weather
  // - check_market_price
  // - report_crop_issue
}
```

**Language Support:**
- Hindi, Tamil, Telugu as initial languages
- Extensible architecture for adding more languages
- Uses pre-trained models fine-tuned on agricultural vocabulary
- Handles code-mixing (mixing local language with English terms)

### Sync Engine

**Interface:**
```
class SyncEngine {
  // Connectivity management
  checkConnectivity() -> bool
  getLastSyncTime() -> timestamp
  
  // Data synchronization
  queueUpdate(update_data) -> void
  syncPendingUpdates() -> Result<sync_report>
  fetchExternalData() -> Result<void>
  
  // Conflict resolution
  resolveConflict(local_data, remote_data) -> resolved_data
  
  // Background tasks
  startPeriodicSync(interval_minutes) -> void
  stopPeriodicSync() -> void
}
```

**Sync Strategy:**
- Queue all local updates with timestamps
- When connectivity available, push local updates first
- Then fetch external data (weather, market)
- Resolve conflicts using "last write wins" with coordinator override
- Maintain sync log for debugging and audit

## Correctness Properties


*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Data Integrity Properties

**Property 1: Data completeness**
*For any* data update (crop, water, weather, or market data), storing it in the Digital_Twin should result in all required fields being present and retrievable.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

**Property 2: Timestamp and history preservation**
*For any* data update to the Digital_Twin, the update should be timestamped and the historical record should be preserved, allowing retrieval of previous values.
**Validates: Requirements 1.5**

**Property 3: Input validation**
*For any* invalid or incomplete data (missing required fields, inconsistent values), attempting to store it in the Digital_Twin should be rejected with an appropriate error.
**Validates: Requirements 1.6**

**Property 4: Backup and restore round-trip**
*For any* village data state, backing up the data and then restoring it should produce an equivalent data state.
**Validates: Requirements 10.6**

### Resource Management Properties

**Property 5: Resource capacity invariant**
*For any* resource allocation (water or electricity), the total allocated amount across all farmers should never exceed the available capacity.
**Validates: Requirements 2.6, 4.5**

**Property 6: Resource usage tracking**
*For any* resource consumption event (water or electricity usage), the system should record the usage with farmer ID, amount, and timestamp.
**Validates: Requirements 4.1, 4.2**

**Property 7: Fair resource distribution**
*For any* resource allocation, the distribution should consider field size, crop type, and historical usage, ensuring no farmer is systematically disadvantaged.
**Validates: Requirements 4.4**

**Property 8: Resource threshold alerting**
*For any* resource usage that approaches or exceeds a critical threshold (e.g., 90% capacity), the system should generate an alert to the coordinator.
**Validates: Requirements 4.3**

### Irrigation Coordination Properties

**Property 9: Irrigation schedule considers required factors**
*For any* generated irrigation schedule, the schedule should be influenced by soil moisture levels, crop water requirements, and weather forecasts (changing these inputs should change the schedule).
**Validates: Requirements 2.1**

**Property 10: Irrigation prioritization**
*For any* irrigation schedule generated under limited water conditions, crops with higher criticality (based on growth stage) should be scheduled before lower criticality crops.
**Validates: Requirements 2.3**

**Property 11: Irrigation rescheduling**
*For any* confirmed irrigation slot, if a farmer requests rescheduling, the system should allow it and update the coordination plan without violating resource constraints.
**Validates: Requirements 2.5**

**Property 12: Irrigation notification completeness**
*For any* created irrigation schedule, all farmers with assigned slots in that schedule should receive notifications containing their time slot information.
**Validates: Requirements 2.4**

### Harvest Coordination Properties

**Property 13: Harvest date staggering**
*For any* set of crops of the same type approaching maturity, the generated harvest schedule should distribute harvest dates over time rather than concentrating them on the same date.
**Validates: Requirements 3.2**

**Property 14: Harvest schedule considers market factors**
*For any* generated harvest schedule, the schedule should be influenced by market demand, storage capacity, and transportation availability.
**Validates: Requirements 3.3**

**Property 15: Harvest prediction generation**
*For any* crop in the maturity growth stage, the system should generate a harvest readiness prediction based on growth stage and weather conditions.
**Validates: Requirements 3.1**

**Property 16: Harvest recommendation updates**
*For any* significant market condition change (e.g., price drop > 20%), the system should update harvest recommendations for affected crops and notify the farmers.
**Validates: Requirements 3.5**

**Property 17: Harvest tracking for learning**
*For any* completed harvest, the system should record the actual harvest date and quantity, linking it to the original prediction for future model improvement.
**Validates: Requirements 3.6**

### Voice Interface Properties

**Property 18: Language consistency**
*For any* voice query in a specific language, the synthesized response should be in the same language as the query.
**Validates: Requirements 5.3**

**Property 19: Voice recognition error handling**
*For any* voice input that fails recognition (confidence below threshold), the system should request clarification using a simple prompt.
**Validates: Requirements 5.5**

### Offline Operation Properties

**Property 20: Offline functionality**
*For any* core operation (irrigation schedule query, harvest recommendation query, resource allocation query) performed in offline mode, the system should return results using locally cached data.
**Validates: Requirements 6.1, 6.2**

**Property 21: Offline queue persistence**
*For any* user input or data update made while offline, the update should be queued and persist across system restarts until synchronization occurs.
**Validates: Requirements 6.3**

**Property 22: Automatic synchronization**
*For any* queued updates when connectivity is restored, the sync engine should automatically synchronize them with the central server without manual intervention.
**Validates: Requirements 6.4**

**Property 23: Conflict resolution rules**
*For any* data conflict during synchronization (same data modified locally and remotely), the resolution should prioritize coordinator decisions over farmer decisions, and more recent timestamps over older ones.
**Validates: Requirements 6.5**

**Property 24: Offline mode indication**
*For any* system state (online or offline), the user interface should clearly indicate the current mode and display the last successful synchronization timestamp.
**Validates: Requirements 6.6**

### Coordination and Conflict Resolution Properties

**Property 25: Conflict detection**
*For any* set of resource requests that would violate capacity constraints or create scheduling conflicts, the system should identify and flag all conflicts.
**Validates: Requirements 7.1**

**Property 26: Coordination notification**
*For any* coordination plan that affects multiple farmers, all affected farmers should receive notifications with the plan details.
**Validates: Requirements 7.2**

**Property 27: Modification validation**
*For any* proposed modification to a coordination plan, if the modification would create new conflicts, the system should reject it with an explanation.
**Validates: Requirements 7.4**

**Property 28: Escalation on failed consensus**
*For any* coordination scenario where farmers cannot reach consensus within a defined time period or iteration limit, the system should escalate to the coordinator.
**Validates: Requirements 7.5**

**Property 29: Decision tracking**
*For any* coordination decision (accepted, rejected, or modified plan), the system should log the decision with timestamp, participants, and outcome.
**Validates: Requirements 7.6**

### Predictive Analytics and Alerting Properties

**Property 30: Advance weather alerting**
*For any* adverse weather forecast (e.g., heavy rain, extreme temperature), the system should generate alerts to affected farmers at least 24 hours before the predicted event.
**Validates: Requirements 8.1**

**Property 31: Disease pattern alerting**
*For any* detected crop disease pattern in a field, the system should alert farmers with fields within a defined proximity radius.
**Validates: Requirements 8.2**

**Property 32: Market trend recommendations**
*For any* detected declining price trend (e.g., 3 consecutive days of price drops), the system should generate harvest timing adjustment recommendations for farmers with that crop type.
**Validates: Requirements 8.3**

**Property 33: Water conservation alerting**
*For any* water resource level falling below a critical threshold, the system should alert the coordinator and include conservation measure suggestions.
**Validates: Requirements 8.4**

**Property 34: Alert prioritization**
*For any* set of generated alerts, critical alerts (affecting crop survival or safety) should be delivered before non-critical alerts (informational or optimization suggestions).
**Validates: Requirements 8.5**

**Property 35: Alert preference respect**
*For any* farmer with configured alert preferences, alerts should only be delivered through the farmer's preferred channels and for the selected alert types.
**Validates: Requirements 8.6**

### Security and Privacy Properties

**Property 36: Authentication requirement**
*For any* request to access farmer-specific data, the request should be rejected if the requester is not authenticated.
**Validates: Requirements 9.2**

**Property 37: Authorization enforcement**
*For any* authenticated farmer requesting data, the system should only return data that the farmer owns or that has been explicitly shared with them.
**Validates: Requirements 9.3**

**Property 38: Sharing control**
*For any* farmer's data sharing preferences, the system should enforce those preferences, preventing access by farmers or coordinators not included in the sharing list.
**Validates: Requirements 9.4**

**Property 39: Audit logging**
*For any* data access or modification operation, the system should create an audit log entry with timestamp, user ID, operation type, and affected data.
**Validates: Requirements 9.5**

### System Administration Properties

**Property 40: Account management operations**
*For any* coordinator action to add, remove, or modify a farmer account, the operation should succeed and be reflected in the system immediately.
**Validates: Requirements 10.2**

**Property 41: Error logging and notification**
*For any* system error (exception, failed operation, timeout), the system should log the error details and notify the coordinator.
**Validates: Requirements 10.3**

**Property 42: Metrics collection**
*For any* system operation, relevant performance metrics (response time, success/failure, resource usage) should be collected and stored for analysis.
**Validates: Requirements 10.4**

## Error Handling

### Error Categories

**Data Validation Errors**
- Missing required fields
- Invalid data types or formats
- Constraint violations (e.g., negative values, future dates in the past)
- Response: Return detailed error message, do not store invalid data

**Resource Constraint Errors**
- Insufficient water or electricity capacity
- Scheduling conflicts
- Storage capacity exceeded
- Response: Reject request, suggest alternatives or wait times

**Connectivity Errors**
- Network timeout
- Server unreachable
- Sync failures
- Response: Queue operations for later, continue in offline mode, notify user of offline status

**Authentication/Authorization Errors**
- Invalid credentials
- Insufficient permissions
- Expired sessions
- Response: Reject request, prompt for re-authentication, log security event

**System Errors**
- Database failures
- Service crashes
- Out of memory
- Response: Log error details, notify coordinator, attempt graceful degradation

### Error Recovery Strategies

**Automatic Retry**
- Network operations: 3 retries with exponential backoff
- Database operations: 2 retries with 1-second delay
- External API calls: 3 retries with 5-second delay

**Graceful Degradation**
- If weather service unavailable, use cached forecasts with staleness warning
- If market service unavailable, use historical price averages
- If voice service unavailable, fall back to text interface

**Data Consistency**
- Use database transactions for multi-step operations
- Implement rollback on partial failures
- Maintain operation logs for manual recovery if needed

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, extreme conditions)
- Error conditions and exception handling
- Integration points between components

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained
- Round-trip properties for serialization and parsing

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for JavaScript/TypeScript or `Hypothesis` for Python

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: gramanetra-ai, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
// Feature: gramanetra-ai, Property 5: Resource capacity invariant
test('resource allocations never exceed capacity', () => {
  fc.assert(
    fc.property(
      fc.array(irrigationRequest()),
      fc.float({min: 1000, max: 100000}), // capacity
      (requests, capacity) => {
        const schedule = generateIrrigationSchedule(requests, capacity);
        const totalAllocated = schedule.slots.reduce(
          (sum, slot) => sum + slot.water_allocation_liters, 
          0
        );
        return totalAllocated <= capacity;
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Requirements

**Component-Level Testing**:
- Digital Twin Engine: 90% code coverage
- Coordination Service: 90% code coverage
- Voice Service: 80% code coverage (speech models are black boxes)
- Sync Engine: 85% code coverage

**Integration Testing**:
- End-to-end workflows (request irrigation → schedule → notify)
- Offline-to-online transitions
- Multi-user coordination scenarios
- Error recovery paths

**Performance Testing**:
- Response time < 500ms for queries
- Schedule generation < 5 seconds for 100 farmers
- Voice transcription < 2 seconds for 10-second audio
- Sync completion < 30 seconds for 1000 queued updates

### Test Data Generation

**Generators for Property Tests**:
- Random crop data with valid field references
- Random irrigation requests with time preferences
- Random market data with realistic price ranges
- Random weather data with seasonal patterns
- Random farmer profiles with varying field sizes

**Edge Cases to Cover**:
- Empty villages (no farmers, no crops)
- Single farmer scenarios
- Maximum capacity scenarios (100+ farmers)
- Extreme weather conditions
- Market price crashes (sudden 50%+ drops)
- Complete offline operation (no sync for 7+ days)

### Continuous Testing

**Pre-commit Hooks**:
- Run unit tests
- Run linting and type checking
- Verify no console.log or debug statements

**CI/CD Pipeline**:
- Run full unit test suite
- Run property-based tests with 100 iterations
- Run integration tests
- Generate coverage reports
- Deploy to staging on main branch

**Monitoring in Production**:
- Track property violations in production logs
- Alert on repeated failures of the same property
- Collect metrics on voice recognition accuracy
- Monitor sync success rates and latency
