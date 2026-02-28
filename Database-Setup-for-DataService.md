# The following are the tables we will use in the DataService
***

### Player
{ Id, Username, StartGg_Id }
### Player_EventGroupStats 
{ StartGg_Id, EventGroupId, PlayerElo }
### Player_EventsAttended 
{ StartGg_Id, EventId }
### HeadToHead
{EventGroupId, P1_StartGg_Id, P2_StartGg_Id, P1_Wins, P2_Wins }
### EventGroups
{ Id, Name, Description, PrivacyLevel, OwnerId}
### GroupAdmins
{ EventGroupId, UserId }
### Event
{ Id, Name, StartGg_Link, TournamentName, AttendeeCount, Img, StartGg_Id, EventDate }
### Events_InEventGroup
{ EventId, EventGroupId }


