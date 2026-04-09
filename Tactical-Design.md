# Division of Bounded Contexts

### 1. User Authentication - Generic Subdomain
**Owner:** Evan Buggy, 22348069<br>
**Other Contributors:** name, id - Assisted with XYZ <br>
**Dependencies:** N/A<br>

<img width="auto" height="auto" alt="mermaid-diagram-2026-04-06-234035" src="https://github.com/user-attachments/assets/215498c2-b0b3-4fd5-b90a-91f00d79a29f" />

Note: User Authorization will be a dedicated domain service for stuff like making sure what members can access what event groups

***

### 2. Event Group Management - Core Subdomain
**Owner:** name, id<br>
**Dependencies:** <br>
- Start Gg integration - Start Gg event URL is provided, Start Gg integration fills out appropriate database tables for reading.
- Player Rankings - Requests player info. Player Rankings then returns player Elos, players who have attended a given event in a given event group (ordered by Elo) or a list of players in a given event group (ordered by Elo).
- User Authentication - Needs to ensure authenticated users can only access allocated resources (eg, private event groups)

***

### 3. Start Gg Integration - Supporting Subdomain
**Owner:** Liam Kelly, 22346317<br>
**Dependencies:**<br>
- Event Group Management - Receives request to importEvent from Event Group Management (gets a URL & EventGroupId)
<img width="797" height="844" alt="startGgIntegrationUml drawio" src="https://github.com/user-attachments/assets/5201b8bf-b751-41e5-acd6-26b94092ea86" />

***

### 4. Player Rankings - Supporting Subdomain
**Owner:** name, id<br>
**Dependencies:**<br>
- Start Gg Integration - listens for an event from Start Gg Integration (EventImported), Elo for involved players is then recalculated.
- Events should not be able to be edited once created.
- 
***


# Inter‑service communication (Contracts)

### 3. Start Gg Integration
**Owner:** Liam Kelly, 22346317<br>
**Communication Method:**<br>
Event Group Management should use the "StartGgApiHandler" and use:<br>
- String importEvent(String url, int eventGroupId)<br>
<br>
The String that importEvent returns will either mark the import as a failure with a message, ie. Import failed: (failure message) or as a success, ie. Import complete for (tournament):(event)... has (match count) matches among (entrant count) entrants.<br>
<br>
The following events will get published:<br>
<br>
- EventImported(int importId, int eventGroupId, List<ImportedMatch> matches, List<Player> players, StartGgEvent myEvent)<br>
- ImportFailure(int importId, String reason)<br>

Which will be used by the appropriate services to do their own jobs (eg. head to head scores, player elo, Event Group displays, etc.