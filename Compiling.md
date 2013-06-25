# Compiling ArangoDB from scratch

 <a href="Installing">prev</a> | <a href="InstallManual">home</a> | next 
<ul><li><a href="Compiling">Compiling ArangoDB from scratch</a>
<ul><li><a href="Compiling#wiki-1CompilingIntro">Compiling ArangoDB</a>
<ul><li><a href="Compiling#wiki-1CompilingAmazonMicroInstance">Amazon Micro Instance</a></li>
<li><a href="Compiling#wiki-1CompilingRHEL">Red Hat Enterprise Linux</a></li>
</ul>
</li>
<li><a href="Compiling#wiki-1CompilingAIO">All-In-One Version</a>
<ul><li><a href="Compiling#wiki-1CompilingAIOPrerequisites">Basic System Requirements</a></li>
<li><a href="Compiling#wiki-1DownloadSourceAIO">Download the Source</a></li>
<li><a href="Compiling#wiki-1CompilingAIOConfigure">Configure</a></li>
<li><a href="Compiling#wiki-1CompilingAIOCompile">Compile</a></li>
<li><a href="Compiling#wiki-1CompilingAIOTest">Test</a></li>
<li><a href="Compiling#wiki-1CompilingAIOInstall">Install</a></li>
</ul>
</li>
<li><a href="Compiling#wiki-1CompilingDevel">Devel Version</a>
<ul><li><a href="Compiling#wiki-1CompilingDevelPrerequisites">Basic System Requirements</a></li>
<li><a href="Compiling#wiki-1DownloadSourceDevel">Download the Source</a></li>
<li><a href="Compiling#wiki-1CompilingDevelSetup">Setup</a></li>
<li><a href="Compiling#wiki-1CompilingDevelConfigure">Configure</a> </li>
</ul>
</li>
</ul>
</li>
</ul>


  

<a name="1CompilingIntro"></a>

## Compiling ArangoDB

The following sections describe how to compile and build the ArangoDB from scratch. The ArangoDB will compile on most Linux and Mac OS X systems. It assumes that you use the GNU C++ compiler to compile the source. The ArangoDB has been tested with the GNU C++ compiler, but should compile with any Posix compliant compiler. Please let us know, whether you successfully compiled it with another C++ compiler.

There are possibilities:


<ul><li>all-in-one: this version contains the source code of the ArangoDB, all generated files from the autotools, FLEX, and BISON as well as a version of V8, libev, and ICU.</li>
</ul>



<ul><li>devel: this version contains the development version of the ArangoDB. Use this branch, if you want to make changes to ArangoDB source.</li>
</ul>


The devel version requires a complete development environment, while the all-in-one version allows you to compile the ArangoDB without installing all the prerequisites. The disadvantage is that it takes longer to compile and you cannot make changes to the flex or bison files.

<a name="1CompilingAmazonMicroInstance"></a>

### Amazon Micro Instance

@sohgoh has reported that it is very easy to install ArangoDB on an Amazon Micro Instance: 

    amazon> sudo yum install readline-devel
    amazon> ./configure
    amazon> make
    amazon> make install


For detailed instructions see the following section.

<a name="1CompilingRHEL"></a>

### Red Hat Enterprise Linux

We provide packages for the latest version of RHEL. If you need to run ArangoDB on an older version, please follow the instructions:


<ul><li>install the source from GITHUB or <a href="http://www.arangodb.org/download">http://www.arangodb.org/download</a></li>
<li>install at least Pythin 2.7.4 from <a href="http://www.python.org/ftp/python/2.7.4/Python-2.7.4.tar.bz2">http://www.python.org/ftp/python/2.7.4/Python-2.7.4.tar.bz2</a></li>
</ul>


Compile Python - this is needed in order to compile V8. 

    rhel> bzip2 -d Python-2.7.4.tar.bz2 && tar xf Python-2.7.4.tar 
    rhel> cd Python-2.7.4
    rhel> ./configure
    rhel> make
    rhel> sudo make install


Compile ArangoDB 

    rhel> cd ArangoDB
    rhel> ./configure --enable-all-in-one-v8 --enable-all-in-one-icu --enable-all-in-one-libev LDFLAGS=-lncurses
    rhel> make
    rhel> sudo make install


For detailed instructions see the following section.

<a name="1CompilingAIO"></a>

## All-In-One Version

<a name="1CompilingAIOPrerequisites"></a>

### Basic System Requirements

Verify that your system contains:


<ul><li>the GNU C++ compiler "g++" and standard C++ libraries</li>
<li>the GNU make</li>
</ul>


In addition you will need the following library:


<ul><li>the GNU readline library</li>
<li>the OpenSSL library</li>
</ul>


Under Mac OS X you also need to install:


<ul><li>Xcode</li>
<li>scons</li>
</ul>


<a name="1DownloadSourceAIO"></a>

### Download the Source

Download the latest source using GIT: 

    git clone git://github.com/triAGENS/ArangoDB.git


<a name="1CompilingAIOConfigure"></a>

### Configure

Switch into the ArangoDB directory 

    cd ArangoDB


In order to configure the build environment execute 

    ./configure --enable-all-in-one-v8 --enable-all-in-one-libev --enable-all-in-one-icu


to setup the makefiles. This will check the various system characteristics and installed libraries.

<a name="1CompilingAIOCompile"></a>

### Compile

Compile the program by executing 

    make


This will compile the ArangoDB and create a binary of the server in 

    ./bin/arangod


<a name="1CompilingAIOTest"></a>

### Test

Create an empty directory 

    unix> mkdir /tmp/database-dir


Check the binary by starting it using the command line. 

    unix> ./bin/arangod -c etc/relative/arangod.conf --server.endpoint tcp://127.0.0.1:12345 --server.disable-authentication true /tmp/database-dir


This will start up the ArangoDB and listen for HTTP requests on port 12345 bound to IP address 127.0.0.1. You should see the startup messages 

    2012-02-05T13:23:52Z  [455] INFO ArangoDB (version 1.x.y) is ready for business
    2012-02-05T13:23:52Z  [455] INFO HTTP client port: 12345
    2012-02-05T13:23:52Z  [455] INFO Have Fun!


If it fails with a message about the database directory, please make sure the database directory you specified exists and can be written into.

Use your favorite browser to access the URL 

    http://127.0.0.1:12345/version


This should produce a JSON object like 

    {"server" : "arango", "version" : "1.x.y"}


as result.

<a name="1CompilingAIOInstall"></a>

### Install

Install everything by executing 

    make install


You must be root to do this or at least have write permission to the corresponding directories.

The server will by default be installed in 

    /usr/sbin/arangod


The configuration file will be installed in 

    /etc/arangodb/arangod.conf


The database will be installed in 

    /var/lib/arangodb


The arango shell will be installed in 

    /usr/bin/arangosh


<a name="1CompilingDevel"></a>

## Devel Version

<a name="1CompilingDevelPrerequisites"></a>

### Basic System Requirements

Verify that your system contains


<ul><li>the GNU C++ compiler "g++" and standard C++ libraries</li>
<li>the GNU autotools (autoconf, automake)</li>
<li>the GNU make</li>
<li>the GNU scanner generator FLEX, at least version 2.3.35</li>
<li>the GNU parser generator BISON, at least version 2.4</li>
<li>Python, version 2 or 3</li>
</ul>


In addition you will need the following libraries


<ul><li>libev in version 3 or 4</li>
<li>Google's V8 engine</li>
<li>the ICU library</li>
<li>the GNU readline library</li>
<li>the OpenSSL library</li>
<li>the Boost test framework library (boost_unit_test_framework)</li>
</ul>


To compile Google V8 yourself, you will also need Python 2 and SCons.

Some distributions, for example Centos 5, provide only very out-dated versions of FLEX, BISON, and the V8 engine. In that case you need to compile newer versions of the programs and/or libraries.

Install or download the prerequisites


<ul><li>Google's V8 engine (see <a href="http://code.google.com/p/v8">http://code.google.com/p/v8</a>)</li>
<li>SCons for compiling V8 (see <a href="http://www.scons.org">http://www.scons.org</a>)</li>
<li>libev (see <a href="http://software.schmorp.de/pkg/libev.html">http://software.schmorp.de/pkg/libev.html</a>)</li>
<li>OpenSSL (<a href="http://openssl.org/">http://openssl.org/</a>)</li>
</ul>


if neccessary. Most linux systems already supply RPM or DEP for these packages. Please note that you have to install the development packages.

<a name="1DownloadSourceDevel"></a>

### Download the Source

Download the latest source using GIT: 

    git clone git://github.com/triAGENS/ArangoDB.git


<a name="1CompilingDevelSetup"></a>

### Setup

Switch into the ArangoDB directory 

    cd ArangoDB


The source tarball contains a pre-generated "configure" script. You can regenerate this script by using the GNU auto tools. In order to do so, execute 

    make setup


This will call aclocal, autoheader, automake, and autoconf in the correct order.

<a name="1CompilingDevelConfigure"></a>

### Configure

In order to configure the build environment execute 

    unix> ./configure --disable-all-in-one-v8 --disable-all-in-one-libev --disable-all-in-one-icu --enable-maintainer-mode


to setup the makefiles. This will check for the various system characteristics and installed libraries.

Now continue with <a href="Compiling#wiki-1CompilingAIOCompile">Compile</a>.

The following configuration options exists:

<tt>--enable-all-in-one-libev</tt> tells the build system to use the bundled version of LIBEV instead of using the system version.

<tt>--disable-all-in-one-libev</tt> tells the build system to use the installed system version of LIBEV instead of compiling the supplied version from the 3rdParty directory in the make run.

<tt>--enable-all-in-one-v8</tt> tells the build system to use the bundled version of V8 instead of using the system version.

<tt>--disable-all-in-one-v8</tt> tells the build system to use the installed system version of V8 instead of compiling the supplied version from the 3rdParty directory in the make run.

<tt>--enable-all-in-one-icu</tt> tells the build system to use the bundled version of ICU instead of using the system version.

<tt>--disable-all-in-one-icu</tt> tells the build system to use the installed system version of ICU instead of compiling the supplied version from the 3rdParty directory in the make run.

<tt>--enable-maintainer-mode</tt> tells the build system to use BISON and FLEX to regenerate the parser and scanner files. If disabled, the supplied files will be used so you cannot make changes to the parser and scanner files. You need at least BISON 2.4.1 and FLEX 2.5.35. This option also allows you to make changes to the error messages file, which is converted to js and C header files using Python. You will need Python 2 or 3 for this. Furthermore, this option enables additional test cases to be executed in a <tt>make unittests</tt> run. You also need to install the Boost test framework for this. 


