# Compiling the AvocadoDB

The following sections describe how to compile and build the AvocadoDB
from scratch. The AvocadoDB will compile on most Linux and Mac OS X
systems. It assumes that you use the GNU C++ compiler to compile the
source. The AvocadoDB has been tested with the GNU C++ compiler, but
should compile with any Posix compliant compiler. Please let us know,
whether you successfully compiled it with another C++ compiler.

There are two branches:

<ul><li>
all-in-one: this branch contains the source code of the AvocadoDB, all
generated files from the autotools, FLEX, and BISON as well as a version
of V8, libev and boost
</li></ul>


<ul><li>
master: this branch contains the development version of the AvocadoDB,
use this branch, if you want to make changes to AvocadoDB source
</li></ul>


The master branch requires a complete development environment, while the
all-in-one branch allows you to compile the AvocadoDB without installing
all the prerequisites.

<hr>

<ol><li>
<a href="Compiling#wiki-1CompilingAIO">All In One Branch</a>
<ol><li>
<a href="Compiling#wiki-1CompilingAIOPrerequisites">Basic System
Requirements</a>
</li><li>
<a href="Compiling#wiki-1DownloadSourceAIO">Download the Source</a>
</li><li>
<a href="Compiling#wiki-1CompilingAIOConfigure">Configure</a>
</li><li>
<a href="Compiling#wiki-1CompilingAIOCompile">Compile</a>
</li><li>
<a href="Compiling#wiki-1CompilingAIOTest">Test</a>
</li><li>
<a href="Compiling#wiki-1CompilingAIOInstall">Install</a>
</li></ol>
</li><li>
<a href="Compiling#wiki-1CompilingMaster">Master Branch</a>
<ol><li>
<a href="Compiling#wiki-1CompilingMasterPrerequisites">Basic System
Requirements</a>
</li><li>
<a href="Compiling#wiki-1DownloadSourceMaster">Download the Source</a>
</li><li>
<a href="Compiling#wiki-1CompilingMasterSetup">Setup</a>
</li><li>
<a href="Compiling#wiki-1CompilingMasterConfigure">Configure</a>
</li><li>
<a href="Compiling#wiki-1CompilingMasterCompile">Compile</a>
</li><li>
<a href="Compiling#wiki-1CompilingMasterTest">Test</a>
</li><li>
<a href="Compiling#wiki-1CompilingMasterInstall">Install</a>
</li></ol>
</li></ol>



<hr>



<a name="1CompilingAIO"></a>
## All In One Branch

<a name="1CompilingAIOPrerequisites"></a>
### Basic System Requirements

Verify that your system contains

<ul><li>
the GNU C++ compiler "g++" and standard C++ libraries
</li><li>
the GNU make
</li></ul>


In addition you will need the following libraries

<ul><li>
the GNU readline library
</li><li>
the GNU ncurses library in version 5 or 6
</li></ul>


Under MacOS X you additional need to install

<ul><li>
Xcode
</li><li>
scons
</li></ul>


<a name="1DownloadSourceAIO"></a>
### Download the Source

Download the latest source using GIT:

<tt>git clone -b all-in-one git://github.com/triAGENS/AvocadoDB.git</tt>

Note that you must use the <tt>-b</tt> option to check out the branch
<tt>all-in-one</tt>.

<a name="1CompilingAIOConfigure"></a>
### Configure

Switch into the AvocadoDB directory

<tt>cd AvocadoDB</tt>

In order to configure the build environment execute

<tt>./configure</tt>

to setup the makefiles. This will check for the various system
characteristics and installed libraries.

<a name="1CompilingAIOCompile"></a>
### Compile

Compile the program by executing

<tt>make</tt>

This will compile the AvocadoDB and create a binary of the server in

<tt>./avocadodb</tt>

<a name="1CompilingAIOTest"></a>
### Test

Check the binary by starting it using the command line.

<tt>./avocado --server.http-port 12345 /tmp/vocbase</tt>

This will start up the AvocadoDB and listen for HTTP requests on port
12345 bound to any address. You should see the startup messages

    > ./avocado --server.http-port 12345 /tmp/vocbase
    2012-02-05T13:23:52Z  [455] INFO AvocadoDB (version 0.0.8 [exported]) is ready for business
    2012-02-05T13:23:52Z  [455] INFO HTTP client port: 12345
    2012-02-05T13:23:52Z  [455] INFO HTTP admin port: localhost:8530
    2012-02-05T13:23:52Z  [455] INFO Have Fun!

Use your favorite browser to access the URL

<tt>[http://localhost:12345/version](http://localhost:12345/version)</tt>

This should produce a JSON object like

<tt>{"server":"avocado","version":"0.0.8 [exported]"}</tt>

as result.

<a name="1CompilingAIOInstall"></a>
### Install

Install everything by executing

<tt>make install</tt>

You must be root to do this or at least have write permission to the
corresponding directories.

<a name="1CompilingMaster"></a>
## Master Branch

<a name="1CompilingMasterPrerequisites"></a>
### Basic System Requirements

Verify that your system contains

<ul><li>
the GNU C++ compiler "g++" and standard C++ libraries
</li><li>
the GNU autotools (autoconf, automake)
</li><li>
the GNU make
</li><li>
the GNU scanner generator FLEX
</li><li>
the GNU parser generator BISON
</li></ul>


In addition you will need the following libraries

<ul><li>
libev in version 3 or 4
</li><li>
Google's V8 engine
</li><li>
the GNU readline library
</li><li>
the GNU ncurses library in version 5 or 6
</li><li>
boost header files, at least version 1.33
</li></ul>


Some distributions, for example Centos 5, provide only very out-dated
versions of FLEX, BISON, and the V8 engine. In that case you need to
compile newer versions of the programs and/or libraries.

Install or download the prerequisites

<ul><li>
boost development package (see www.boost.org), at least version 1.33
</li><li>
Google's V8 engine (see code.google.com/p/v8)
</li><li>
libev (see software.schmorp.de/pkg/libev.html)
</li></ul>


if neccessary. Most linux systems already supply RPM or DEP for there
packages. Please note that you have to install the development packages.

<a name="1DownloadSourceMaster"></a>
### Download the Source

Download the latest source using GIT:

<tt>git clone git://github.com/triAGENS/AvocadoDB.git</tt>

<a name="1CompilingMasterSetup"></a>
### Setup

Switch into the AvocadoDB directory

<tt>cd AvocadoDB</tt>

The source tarball contains a pre-generated "configure" script. You can
regenerate this script by using the GNU auto tools. In order to do so,
execute

<tt>make setup</tt>

This will call aclocal, autoheader, automake, and autoconf in the
correct order.

<a name="1CompilingMasterConfigure"></a>
### Configure

In order to configure the build environment execute

<tt>./configure</tt>

to setup the makefiles. This will check for the various system
characteristics and installed libraries. If the configure scripts fail
to find the boost library, check that C++ is installed and working and
that the boost-devel package was successfully installed.

<a name="1CompilingMasterCompile"></a>
### Compile

Compile the program by executing

<tt>make</tt>

This will compile the AvocadoDB and create a binary of the server in

<tt>./avocadodb</tt>

<a name="1CompilingMasterTest"></a>
### Test

Check the binary by starting it using the command line.

<tt>./avocado --server.http-port 12345 /tmp/vocbase</tt>

This will start up the AvocadoDB and listen for HTTP requests on port
12345 bound to any address. You should see the startup messages

    > ./avocado --server.http-port 12345 /tmp/vocbase
    2012-02-05T13:23:52Z  [455] INFO AvocadoDB (version 0.0.8 [exported]) is ready for business
    2012-02-05T13:23:52Z  [455] INFO HTTP client port: 12345
    2012-02-05T13:23:52Z  [455] INFO HTTP admin port: localhost:8530
    2012-02-05T13:23:52Z  [455] INFO Have Fun!

Use your favorite browser to access the URL

<tt>[http://localhost:12345/version](http://localhost:12345/version)</tt>

This should produce a JSON object like

<tt>{"server":"avocado","version":"0.0.8 [exported]"}</tt>

as result.

<a name="1CompilingMasterInstall"></a>
### Install

Install everything by executing

<tt>make install</tt>

You must be root to do this or at least have write permission to the
corresponding directories.
