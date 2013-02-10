# Installing ArangoDB

<a href="IndexBitArray.html">prev</a> | <a href="InstallManual.html">home</a> | <a href="Compiling.html">next</a>


<ul><li><a href="Installing">Installing ArangoDB</a>
<ul><li><a href="Installing#wiki-1InstallingLinux">Linux </a></li>
<li><a href="Installing#wiki-1InstallingLinuxPackageManager">Using a Package Manager to install ArangoDB </a>
<ul><li><a href="Installing#wiki-1InstallingDebian">Linux-Mint</a></li>
</ul>
</li>
<li><a href="Installing#wiki-1InstallingMacOSX">Mac OS X </a>
<ul><li><a href="Installing#wiki-1InstallingMacOSXHomebrew">Homebrew </a></li>
<li><a href="Installing#wiki-1InstallingMacOSXAppStore">Apples App Store </a> </li>
</ul>
</li>
</ul>
</li>
</ul>


 

<a name="1InstallingLinux"></a>

## Linux 

You can find binary packages for various Linux distributions <a href="http://www.arangodb.org/download/">here</a>.

We provide packages for


<ul><li>Centos</li>
<li>Debian</li>
<li>Fedora</li>
<li>Mandriva</li>
<li>OpenSUSE</li>
<li>RedHat RHEL</li>
<li>SUSE SLE</li>
<li>Ubuntu</li>
</ul>


<a name="1InstallingLinuxPackageManager"></a>

### Using a Package Manager to install ArangoDB 

Follow the instructions on the download page to use your favorite package manager for the major distributions. After setting up the ArangoDB repository you can then easily install ArangoDB using yum, aptitude, urpmi, or zypper.

### Gentoo




Please use the <a href="https://github.com/mgiken/portage-overlay/tree/master/dev-db/ArangoDB">portage</a> provided by @mgiken.

<a name="1InstallingDebian"></a>

#### Linux-Mint

Download and import GPG-PublicKey 

    wget -O RPM-GPG-KEY-www.arangodb.org http://www.arangodb.org/repositories/PublicKey
    apt-key add RPM-GPG-KEY-www.arangodb.org


Add the corresponding repository in file <tt>/etc/apt/sources.list</tt>: 

    deb http://www.arangodb.org/repositories LinuxMint-13 main


Update the repository data: 

    aptitude update


Now you should be able to search for arangodb: 

    aptitude search arangodb


In order to install arangodb: 

    aptitude install arangodb


## Using Vagrant and Chef




A Chef recipe is available from jbianquetti at 

    https://github.com/jbianquetti/chef-arangodb


<a name="1InstallingMacOSX"></a>

## Mac OS X 

You can find the Mac OS X packages here: 

    http://www.arangodb.org/repositories/MacOSX


<a name="1InstallingMacOSXHomebrew"></a>

### Homebrew 

If you are using<a href="http://mxcl.github.com/homebrew/">homebrew</a>, then you can install the ArangoDB using <tt>brew</tt> as follows: 

    brew install arangodb


This will install the current stable version of ArangoDB and all dependencies within your Homebrew tree. Note that the server will be installed as 

    /usr/local/sbin/arangod


The ArangoDB shell will be install as 

    /usr/local/bin/arangosh


If you want to install the latest version use: 

    brew install --HEAD arangodb


<a name="1InstallingMacOSXAppStore"></a>

### Apples App Store 

ArangoDB is available in Apple's App-Store. Please note, that it sometimes take a few days or weeks until the latest versions will be available. 


