# Module "fs"




<ul><li><a href="JSModuleFs">Module "fs"</a>
<ul><li><a href="JSModuleFs#wiki-1JSModuleFsExists">fs.exists</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsIsDirectory">fs.isDirectory</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsListTree">fs.listTree</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsMove">fs.move</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRemove">fs.remove</a> </li>
</ul>
</li>
</ul>


 The implementation follows the CommonJS specification <a href="http://wiki.commonjs.org/wiki/Filesystem/A/0">Filesystem/A/0</a>.

<a name="1JSModuleFsExists"></a>


  fs.exists(  path  )  

Returns true if a file (of any type) or a directory exists at a given path. If the file is a broken symbolic link, returns false. 

<a name="1JSModuleFsIsDirectory"></a>


  fs.isDirectory(  path  )  

Returns true if the  path   points to a directory. 

<a name="1JSModuleFsListTree"></a>


  fs.listTree(  path  )  

The function returns an array that starts with the given path, and all of the paths relative to the given path, discovered by a depth first traversal of every directory in any visited directory, reporting but not traversing symbolic links to directories. The first path is always <tt>""</tt>, the path relative to itself. 

<a name="1JSModuleFsMove"></a>


  fs.move(  source  ,  destination  )  

Moves  source   to  destination  . Failure to move the file, or specifying a directory for target when source is a file will throw an exception. 

<a name="1JSModuleFsRemove"></a>


  fs.remove(  filename  )  

Removes the file  filename   at the given path. Throws an exception if the path corresponds to anything that is not a file or a symbolic link. If "path" refers to a symbolic link, removes the symbolic link. 


