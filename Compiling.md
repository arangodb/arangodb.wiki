# Compiling the ArangoDB from scratch

The following sections describe how to compile and build the ArangoDB from scratch. The ArangoDB will compile on most Linux and Mac OS X systems. It assumes that you use the GNU C++ compiler to compile the source. The ArangoDB has been tested with the GNU C++ compiler, but should compile with any Posix compliant compiler. Please let us know, whether you successfully compiled it with another C++ compiler.

There are possibilities:

<ul><li>all-in-one: this version contains the source code of the ArangoDB, all generated files from the autotools, FLEX, and BISON as well as a version of V8, libev and boost</li></ul>


<ul><li>devel: this version contains the development version of the ArangoDB. Use this branch, if you want to make changes to ArangoDB source.</li></ul>


The devel version requires a complete development environment, while the all-in-one version allows you to compile the ArangoDB without installing all the prerequisites. The disadvantage is that it takes longer to compile and you cannot make changes to the flex or bison files.

<hr>

<ul><li><a href="Compiling">Compiling the ArangoDB from scratch</a> <ul><li><a href="Compiling#wiki-1CompilingAmazonMicroInstance">Amazon Micro Instance</a> </li><li><a href="Compiling#wiki-1CompilingAIO">All-In-One Version</a> <ul><li><a href="Compiling#wiki-1CompilingAIOPrerequisites">Basic System Requirements</a>  </li><li><a href="Compiling#wiki-1DownloadSourceAIO">Download the Source</a>  </li><li><a href="Compiling#wiki-1CompilingAIOConfigure">Configure</a>  </li><li><a href="Compiling#wiki-1CompilingAIOCompile">Compile</a>  </li><li><a href="Compiling#wiki-1CompilingAIOTest">Test</a>  </li><li><a href="Compiling#wiki-1CompilingAIOInstall">Install</a>  </li></ul>
</li><li><a href="Compiling#wiki-1CompilingDevel">Devel Version</a> <ul><li><a href="Compiling#wiki-1CompilingDevelPrerequisites">Basic System Requirements</a>  </li><li><a href="Compiling#wiki-1DownloadSourceDevel">Download the Source</a>  </li><li><a href="Compiling#wiki-1CompilingDevelSetup">Setup</a>  </li><li><a href="Compiling#wiki-1CompilingDevelConfigure">Configure</a>  </li></ul>
</li></ul>
</li></ul>



<hr>

 

<a name="1CompilingAmazonMicroInstance"></a>

## Amazon Micro Instance

@sohgoh has reported that it is very easy to install ArangoDB on a Amazon Micro Instance:

<pre> > sudo yum install readline-devel
 > ./configure
 > make
 > make install
</pre>

<a name="1CompilingAIO"></a>

## All-In-One Version

<a name="1CompilingAIOPrerequisites"></a>

### Basic System Requirements

Verify that your system contains:

<ul><li>the GNU C++ compiler "g++" and standard C++ libraries</li><li>the GNU make</li></ul>


In addition you will need the following libraries:

<ul><li>the GNU readline library</li><li>the GNU ncurses library in version 5 or 6</li></ul>


Under Mac OS X you also need to install:

<ul><li>Xcode</li><li>scons</li></ul>


<a name="1DownloadSourceAIO"></a>

### Download the Source

Download the latest source using GIT:

<tt>git clone git://github.com/triAGENS/ArangoDB.git</tt>

<a name="1CompilingAIOConfigure"></a>

### Configure

Switch into the ArangoDB directory

<tt>cd ArangoDB</tt>

In order to configure the build environment execute

<tt>./configure</tt>

to setup the makefiles. This will check the various system characteristics and installed libraries.

<a name="1CompilingAIOCompile"></a>

### Compile

Compile the program by executing

<tt>make</tt>

This will compile the ArangoDB and create a binary of the server in

<tt>./bin/arangod</tt>

<a name="1CompilingAIOTest"></a>

### Test

Check the binary by starting it using the command line.

<tt>./arangod --server.endpoint tcp://127.0.0.1:12345 /tmp/vocbase</tt>

This will start up the ArangoDB and listen for HTTP requests on port 12345 bound to IP address 127.0.0.1. You should see the startup messages

    > ./arangod --server.endpoint tcp://127.0.0.1:12345 /tmp/vocbase
    2012-02-05T13:23:52Z  [455] INFO ArangoDB (version 1.x.y) is ready for business
    2012-02-05T13:23:52Z  [455] INFO HTTP client port: 12345
    2012-02-05T13:23:52Z  [455] INFO Have Fun!


Use your favorite browser to access the URL

<tt>[http://127.0.0.1:12345/version](http://127.0.0.1:12345/version)</tt>

This should produce a JSON object like

<tt>{"server":"arango","version":"0.0.8 [exported]"}</tt>

as result.

Note that starting arangodb in this way will result in error messages being displayed, because the paths are not yet set up. This will be corrected in the next step.

<a name="1CompilingAIOInstall"></a>

### Install

Install everything by executing

<tt>make install</tt>

You must be root to do this or at least have write permission to the corresponding directories.

The server will by default be installed in

<tt>/usr/sbin/arangod</tt>

The configuration file will be installed in

<tt>/etc/arangodb/arangod.conf</tt>

The database will be installed in

<tt>/var/arangodb</tt>

The arango shell will be installed in

<tt>/usr/bin/arangosh</tt>

<a name="1CompilingDevel"></a>

## Devel Version

<a name="1CompilingDevelPrerequisites"></a>

### Basic System Requirements

Verify that your system contains

<ul><li>the GNU C++ compiler "g++" and standard C++ libraries</li><li>the GNU autotools (autoconf, automake)</li><li>the GNU make</li><li>the GNU scanner generator FLEX, at least version 2.3.35</li><li>the GNU parser generator BISON, at least version 2.4</li></ul>


In addition you will need the following libraries

<ul><li>libev in version 3 or 4</li><li>Google's V8 engine</li><li>the GNU readline library</li><li>the GNU ncurses library in version 5 or 6</li><li>boost header files, at least version 1.33</li></ul>


To compile Google V8 yourself, you will also need SCons.

Some distributions, for example Centos 5, provide only very out-dated versions of FLEX, BISON, and the V8 engine. In that case you need to compile newer versions of the programs and/or libraries.

Install or download the prerequisites

<ul><li>boost development package (see www.boost.org)</li><li>Google's V8 engine (see code.google.com/p/v8)</li><li>SCons for compiling V8 (see www.scons.org)</li><li>libev (see software.schmorp.de/pkg/libev.html)</li></ul>


if neccessary. Most linux systems already supply RPM or DEP for these packages. Please note that you have to install the development packages.

<a name="1DownloadSourceDevel"></a>

### Download the Source

Download the latest source using GIT:

<tt>git clone git://github.com/triAGENS/ArangoDB.git</tt>

<a name="1CompilingDevelSetup"></a>

### Setup

Switch into the ArangoDB directory

<tt>cd ArangoDB</tt>

The source tarball contains a pre-generated "configure" script. You can regenerate this script by using the GNU auto tools. In order to do so, execute

<tt>make setup</tt>

This will call aclocal, autoheader, automake, and autoconf in the correct order.

<a name="1CompilingDevelConfigure"></a>

### Configure

In order to configure the build environment execute

<tt>./configure --disable-all-in-one --enable-bison --enable-flex</tt>

to setup the makefiles. This will check for the various system characteristics and installed libraries. If the configure scripts fail to find the boost library, check that C++ is installed and working and that the boost-devel package was successfully installed.

Specifying <tt>disable-all-in-one</tt> will tell the build system to use the installed system versions of boost, V8, and libev instead of compiling these libaries in the make run.

Now continue with <a href="Compiling#wiki-1CompilingAIOCompile">Compile</a>. 


