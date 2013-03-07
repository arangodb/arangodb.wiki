# ArangoDB's DBA Manual (1.3.devel)

 <a href="UserManual">prev</a> | <a href="Home">home</a> | <a href="ImpManual">next</a>


<ul><li><a href="DbaManualBasics">Administrating ArangoDB</a>
<ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsDurability">Mostly Memory/Durability </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsMvcc">AppendOnly/MVCC </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfig">Configuration </a>
<ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigGlobal">Global Configuration </a></li>
<li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigCollection">Per Collection Configuration </a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="HandlingIndexes">Handling Indexes</a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesIntro">Indexes, Identifiers, Handles </a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesResource">Address and ETag of an Index </a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesShell">Working with Indexes </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesCollectionMethods">Collection Methods </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesRead">collection.index</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesReadAll">collection.getIndexes</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDelete">collection.dropIndex</a></li>
</ul>
</li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDatabaseMethods">Database Methods </a>
<ul><li><a href="HandlingIndexes#wiki-1HandlingIndexesDbRead">db._index</a></li>
<li><a href="HandlingIndexes#wiki-1HandlingIndexesDbDelete">db._dropIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexCap">Cap Constraint</a>
<ul><li><a href="IndexCap#wiki-1IndexCapIntro">Introduction to Cap Constraints</a></li>
<li><a href="IndexCap#wiki-1IndexCapShell">Accessing Cap Constraints from the Shell</a>
<ul><li><a href="IndexCap#wiki-1IndexCapShellEnsureCapConstraint">collection.ensureCapConstraint</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexGeo">Geo Indexes</a>
<ul><li><a href="IndexGeo#wiki-1IndexGeoIntro">Introduction to Geo Indexes</a></li>
<li><a href="IndexGeo#wiki-1IndexGeoShell">Accessing Geo Indexes from the Shell</a>
<ul><li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoIndex">collection.ensureGeoIndex</a></li>
<li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoConstraint">collection.ensureGeoConstraint</a></li>
<li><a href="IndexGeo#wiki-1IndexGeoShellGeo">collection.geo</a></li>
<li><a href="IndexGeo#wiki-1IndexGeoShellNear">collection.near</a></li>
<li><a href="IndexGeo#wiki-1IndexGeoShellWithin">collection.within</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexFulltext">Fulltext indexes</a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextIntro">Introduction to Fulltext Indexes</a></li>
<li><a href="IndexFulltext#wiki-1IndexFulltextShell">Accessing Fulltext Indexes from the Shell</a>
<ul><li><a href="IndexFulltext#wiki-1IndexFulltextShellEnsureFulltextIndex">collection.ensureFulltextIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexHash">Hash Indexes</a>
<ul><li><a href="IndexHash#wiki-1IndexHashIntro">Introduction to Hash Indexes</a></li>
<li><a href="IndexHash#wiki-1IndexHashShell">Accessing Hash Indexes from the Shell</a>
<ul><li><a href="IndexHash#wiki-1IndexHashShellEnsureUniqueConstraint">collection.ensureUniqueConstraint</a></li>
<li><a href="IndexHash#wiki-1IndexHashShellEnsureHashIndex">collection.ensureHashIndex</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexSkiplist">Skip-Lists</a>
<ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistIntro">Introduction to Skiplist Indexes</a></li>
<li><a href="IndexSkiplist#wiki-1IndexSkiplistShell">Accessing Skip-List Indexes from the Shell</a>
<ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureUniqueSkiplist">collection.ensureUniqueSkiplist</a></li>
<li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureSkiplist">collection.ensureSkiplist</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="IndexBitArray">BitArray Indexes</a>
<ul><li><a href="IndexBitArray#wiki-1IndexBitArrayIntro">Introduction to Bit-Array Indexes</a></li>
<li><a href="IndexBitArray#wiki-1IndexBitArrayShell">Accessing BitArray Indexes from the Shell</a>
<ul><li><a href="IndexBitArray#wiki-1IndexBitArrayShellEnsureBitarray">collection.ensureBitarray</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="DbaManualAuthentication">Authentication and Authorisation</a>
<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationIntro">Authentication and Authorisation</a>
<ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationCommandLine">Command-Line Options for the Authentication and Authorisation</a></li>
</ul>
</li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementIntro">Introduction to User Management</a>
<ul><li><a href="DbaManualAuthentication#wiki-1UserManagementSave">users.save</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementDocument">users.document</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementReplace">users.replace</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementRemove">users.remove</a></li>
<li><a href="DbaManualAuthentication#wiki-1UserManagementReload">users.reload</a> </li>
</ul>
</li>
</ul>
</li>
</ul>



<ul><li><a href="DbaManualDatafileDebugger">Datafile Debugger</a> </li>
</ul>



<ul><li><a href="DbaManualEmergencyConsole">Emergency Console</a> </li>
</ul>


 


