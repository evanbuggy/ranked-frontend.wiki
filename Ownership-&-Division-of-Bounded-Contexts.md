# Division of Bounded Contexts

### 1. User Authentication
**Owner:** name, id
**Dependencies:** N/A
### 2. Event Group Management
**Owner:** name, id
**Dependencies:** 
- Start Gg integration - Start Gg event URL is provided, receives structured tournament data (Players, matches, event date, etc.)
- Player Rankings - Player Rankings provides calculated Elo scores, head to head information and Events the players have attended.
- User Authentication - Needs to ensure authenticated users can only access allocated resources (eg, private event groups)
### 3. Start Gg Integration
**Owner:** name, id
**Dependencies:**
- Event Group Management - Recieves event URL, returns structured event data
### 4. Player Rankings
**Owner:** name, id
**Dependencies:**
- Event Group Management - Triggered to handle added player data when triggered by Event Group Management 
- Start Gg Integration - Player info is fetched from Start Gg Integration

