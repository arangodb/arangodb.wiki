# Emergency Console




<ul><li><a href="DbaManualEmergencyConsole">Emergency Console</a> </li>
</ul>


 # In Case Of Disaster




The following command starts a emergency console. See below for a list of frequently used options, see <a href="CommandLine">here</a> for a complete list.

Never start the emergency console for a database which also has a server attached to it. In general the ArangoDB shell is what you want.




    > ./arangod --console --log error /tmp/vocbase
    ArangoDB shell [V8 version 3.9.4, DB version 1.x.y]
    
    arango> 1 + 2;
    3
    
    arango> db.geo.count();
    703
 


