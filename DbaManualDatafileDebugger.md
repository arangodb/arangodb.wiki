# Datafile Debugger

<hr>

<ul><li><a href="DbaManualDatafileDebugger">Datafile Debugger</a>  </li></ul>



<hr>

 AranagoDB uses append-only journals. The corruption should only occur when the database server is kill. In this case, the corruption should only occur in the last object(s) being written to the journal.

If a corruption occurs within a normal datafile, then this can only happen if a hardware fault occurred.

If a journal or datafile is corrupt, shutdown the database server and start the program

<tt>arango-dfdb</tt>

in order to check the consistency of the datafiles and journals. 


