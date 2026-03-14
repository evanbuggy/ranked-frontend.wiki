# Division of Bounded Contexts

<h4>1. User Authentication</h4>
<p>&nbsp; &nbsp; &nbsp;Owner: name, id</p>
<p>&nbsp; &nbsp; &nbsp;Dependencies:N/A</p>
<h4>2. Event Group Management</h4>
<p>&nbsp; &nbsp; &nbsp;Owner: name, id</p>
<p>&nbsp; &nbsp; &nbsp;Dependencies: Start gg integration - Needs event info from Start Gg, Player Rankings - Needs player Elo calculations & lists of Players</p>
<h4>3. Start Gg Integration</h4>
<p>&nbsp; &nbsp; &nbsp;Owner: name, id</p>
<p>&nbsp; &nbsp; &nbsp;Dependencies: Event Group Management - Triggered to get info when requested</p>
<h4>4. Player Rankings</h4>
<p>&nbsp; &nbsp; &nbsp;Owner: name, id</p>
<p>&nbsp; &nbsp; &nbsp;Dependencies:Event Group Management - handles player data from Event Group Management, Start Gg Integration - Gets player info from start gg</p>

