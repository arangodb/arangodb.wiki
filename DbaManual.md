# ArangoDB's DBA Manual (1.1.1)



<ul><li><a href="DbaManualBasics">Administrating ArangoDB</a> <ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsDurability">Mostly Memory/Durability</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsMvcc">AppendOnly/MVCC</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfig">Configuration</a> <ul><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigGlobal">Global Configuration</a> </li><li><a href="DbaManualBasics#wiki-1DbaManualBasicsConfigCollection">Per Collection Configuration</a> </li></ul>
</li></ul>
</li></ul>


 <ul><li><a href="DbaManualAuthentication">Authentication and Authorisation</a> <ul><li><a href="DbaManualAuthentication#wiki-1DbaManualAuthenticationCommandLine">Command-Line Options for the Authentication and Authorisation</a> </li></ul>
</li></ul>


 <ul><li><a href="DbaManualDatafileDebugger">Datafile Debugger</a>  </li></ul>


 <ul><li><a href="DbaManualEmergencyConsole">Emergency Console</a>  </li></ul>


 <ul><li><a href="ShellCollection">Handling Collections</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionIntro">Collections</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionResource">Address of a Collection</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionShell">Working with Collections</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionCollectionMethods">Collection Methods</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionDrop">collection.drop</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionTruncate">collection.truncate</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionProperties">collection.properties</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionFigures">collection.figures</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionLoad">collection.load</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionUnload">collection.unload</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionUnload">collection.rename</a> </li></ul>
</li><li><a href="ShellCollection#wiki-1ShellCollectionDatabaseMethods">Database Methods</a> <ul><li><a href="ShellCollection#wiki-1ShellCollectionRead">db._collection</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionCreate">db._create</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionReadAll">db._collections</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionReadShortCut">db.collection-name</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionDropDb">db._drop</a> </li><li><a href="ShellCollection#wiki-1ShellCollectionTruncateDb">db._truncate</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="ShellIndex">Handling Indexes</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexIntro">Indexes, Identifiers, Handles</a> </li><li><a href="ShellIndex#wiki-1ShellIndexResource">Address and ETag of an Index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexShell">Working with Indexes</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexCollectionMethods">Collection Methods</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexRead">collection.index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexReadAll">collection.getIndexes</a> </li><li><a href="ShellIndex#wiki-1ShellIndexDelete">collection.dropIndex</a> </li></ul>
</li><li><a href="ShellIndex#wiki-1ShellIndexDatabaseMethods">Database Methods</a> <ul><li><a href="ShellIndex#wiki-1ShellIndexDbRead">db._index</a> </li><li><a href="ShellIndex#wiki-1ShellIndexDbDelete">db._dropIndex</a> </li></ul>
</li></ul>


  </li></ul>
</li></ul>


 <ul><li><a href="IndexCap">Cap Constraint</a> <ul><li><a href="IndexCap#wiki-1IndexCapIntro">Cap Constraint</a>  </li><li><a href="IndexCap#wiki-1IndexCapShell">Accessing Cap Constraints from the Shell</a> <ul><li><a href="IndexCap#wiki-1IndexCapShellEnsureCapConstraint">collection.ensureCapConstraint</a> </li></ul>
</li></ul>
</li></ul>


 <ul><li><a href="IndexGeo">Geo Indexes</a> <ul><li><a href="IndexGeo#wiki-1IndexGeoIntro">Geo Indexes</a>  </li><li><a href="IndexGeo#wiki-1IndexGeoShell">Accessing Geo Indexes from the Shell</a> <ul><li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoIndex">collection.ensureGeoIndex</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellEnsureGeoConstraint">collection.ensureGeoConstraint</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellGeo">collection.geo</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellNear">collection.near</a> </li><li><a href="IndexGeo#wiki-1IndexGeoShellWithin">collection.within</a> </li></ul>
</li></ul>
</li></ul>


 <ul><li><a href="IndexHash">Hash Indexes</a> <ul><li><a href="IndexHash#wiki-1IndexHashIntro">Hash Indexes</a>  </li><li><a href="IndexHash#wiki-1IndexHashShell">Accessing Hash Indexes from the Shell</a> <ul><li><a href="IndexHash#wiki-1IndexHashShellEnsureUniqueConstraint">collection.ensureUniqueConstraint</a> </li><li><a href="IndexHash#wiki-1IndexHashShellEnsureHashIndex">collection.ensureHashIndex</a> </li></ul>
</li></ul>
</li></ul>


 <ul><li><a href="IndexSkiplist">Skip-Lists</a> <ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistIntro">Skiplist Indexes</a>  </li><li><a href="IndexSkiplist#wiki-1IndexSkiplistShell">Accessing Skip-List Indexes from the Shell</a> <ul><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureUniqueSkiplist">collection.ensureUniqueSkiplist</a> </li><li><a href="IndexSkiplist#wiki-1IndexSkiplistShellEnsureSkiplist">collection.ensureSkiplist</a> </li></ul>
</li></ul>
</li></ul>


 <ul><li><a href="IndexBitArray">BitArray Indexes</a><ul><li><a href="IndexBitArray#wiki-1IndexBitArrayIntro">Introduction to Bit-Array Indexes </a></li><li><a href="IndexBitArray#wiki-1IndexBitArrayShell">Accessing BitArray Indexes from the Shell </a><ul><li><a href="IndexBitArray#wiki-1IndexBitArrayShellEnsureBitarray">collection.ensureBitarray</a> </li></ul>
</li></ul>
</li></ul>


 

 


