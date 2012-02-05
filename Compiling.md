# Compiling the AvocadoDB

<hr>

<ol><li>
<a href="Compiling#wiki-1CompilingPrerequisites">Basic System
Requirements</a>
</li></ol>



<hr>



The following sections describe how to compile and build the AvocadoDB
from scratch. The AvocadoDB will compile on most Linux and Mac OS X
systems. It assumes that you use the GNU C++ compiler to compile the
source. The AvocadoDB has been tested with the GNU C++ compiler, but
should compile with any Posix compliant compiler. Please let us know,
whether you successfully compiled it with another C++ compiler.

<a name="1CompilingPrerequisites"></a>
<a name="1Basic"></a>
## System Requirements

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
[libev](http://software.schmorp.de/pkg/libev.html) in version 3 or 4
</li><li>
Google's [V8 engine](http://code.google.com/p/v8/)
</li><li>
the GNU readline library
</li><li>
the GNU ncurses library in version 5 or 6
</li><li>
boost header files, at least version 1.33
</li></ul>


Some distributions, for example Centos 5, provide only very out-dated
versions of FLEX, BISON, and the V8. In that case you need to compile
newer versions of the programs and/or libraries.

<a name="1CompilingGenerale"></a>
<a name="1Compile"></a>
## the AvocadoDB

<a name="1Download"></a>
### the Source

Download the latest source using GIT:

<tt>git clone git://github.com/triAGENS/AvocadoDB.git</tt>

<a name="1Prerequisites"></a>
### Prerequisites

Install or download the prerequisites

<ul><li>
boost development package (see
[http://www.boost.org](http://www.boost.org)), at least version 1.33
</li><li>
Google's V8 engine
</li><li>
libev (see
[http://software.schmorp.de/pkg/libev.html](http://software.schmorp.de/pkg/libev.html))
</li></ul>


Most linux systems already supply RPM or DEP for there packages. Please
note that you have to install the development packages.

<a name="1Setup"></a>
### Setup

Switch into the AvocadoDB directory

<tt>cd AvocadoDB</tt>

The source tarball contains a pre-generated "configure" script. You can
regenerate this script by using the GNU auto tools. In order to do so,
execute

<tt>make setup</tt>

This will call aclocal, autoheader, automake, and autoconf in the
correct order.

<a name="1Configure"></a>
### Configure

In order to configure the build environment execute

<tt>./configure</tt>

to setup the makefiles. This will check for the various system
characteristics and installed libraries. If the configure scripts fail
to find the boost library, check that C++ is installed and working and
that the boost-devel package was successfully installed.

<a name="1Compile"></a>
### the AvocadoDB

Compile the program by executing

<tt>make</tt>

This will compile the AvocadoDB and create a binary of the server in

<tt>./avocadodb</tt>

<a name="1Test"></a>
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

<a name="1Install"></a>
### Install

Install everything by executing

<tt>make install</tt>

You must be root to do this or at least have write permission to the
corresponding directories.
