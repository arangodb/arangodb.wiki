# Module "fs"

 <a href="JSModuleConsole">prev</a> | <a href="RefManual">home</a> | <a href="JSModuleGraph">next</a> 
<ul><li><a href="JSModuleFs">Module "fs"</a>
<ul><li><a href="JSModuleFs#wiki-1JSModuleFsIntro">File System Module</a>
<ul><li><a href="JSModuleFs#wiki-1JSModuleFsExists">fs.exists</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsIsDirectory">fs.isDirectory</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsIsFile">fs.isFile</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsList">fs.list</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsListTree">fs.listTree</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsMove">fs.move</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRemove">fs.read</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRead64">fs.read64</a></li>
<li><a href="JSModuleFs#wiki-1JSModuleFsRemove">fs.remove</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1JSModuleFsIntro"></a>

## File System Module

The implementation follows the CommonJS specification <a href="http://wiki.commonjs.org/wiki/Filesystem/A/0">Filesystem/A/0</a>.

<a name="1JSModuleFsExists"></a>
 <tt>fs.exists(<tt>path</tt>) </tt>

Returns true if a file (of any type) or a directory exists at a given path. If the file is a broken symbolic link, returns false. 



<a name="1JSModuleFsIsDirectory"></a>
 <tt>fs.isDirectory(<tt>path</tt>) </tt>

Returns true if the  <tt>path</tt> points to a directory. 



<a name="1JSModuleFsIsFile"></a>
 <tt>fs.isFile(<tt>path</tt>) </tt>

Returns true if the  <tt>path</tt> points to a file. 



<a name="1JSModuleFsList"></a>
 <tt>fs.list(<tt>path</tt>) </tt>

The functions returns the names of all the files in a directory, in lexically sorted order. Throws an exception if the directory cannot be traversed (or path is not a directory).

Note: this means that list("x") of a directory containing "a" and "b" would return ["a", "b"], not ["x/a", "x/b"]. 



<a name="1JSModuleFsListTree"></a>
 <tt>fs.listTree(<tt>path</tt>) </tt>

The function returns an array that starts with the given path, and all of the paths relative to the given path, discovered by a depth first traversal of every directory in any visited directory, reporting but not traversing symbolic links to directories. The first path is always <tt>""</tt>, the path relative to itself. 



<a name="1JSModuleFsMove"></a>
 <tt>fs.move(<tt>source</tt>,  <tt>destination</tt>) </tt>

Moves  <tt>source</tt> to  <tt>destination</tt>. Failure to move the file, or specifying a directory for target when source is a file will throw an exception. 



<a name="1JSModuleFsRead"></a>
 <tt>fs.read(<tt>filename</tt>) </tt>

Reads in a file and returns the content as string. Please note that the file content must be encoded in UTF-8. 



<a name="1JSModuleFsRead64"></a>
 <tt>fs.read64(<tt>filename</tt>) </tt>

Reads in a file and returns the content as string. The file content is Base64 encoded. 



<a name="1JSModuleFsRemove"></a>
 <tt>fs.remove(<tt>filename</tt>) </tt>

Removes the file  <tt>filename</tt> at the given path. Throws an exception if the path corresponds to anything that is not a file or a symbolic link. If "path" refers to a symbolic link, removes the symbolic link. 

 


