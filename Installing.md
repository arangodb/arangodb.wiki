# Installing ArangoDB

<ul><li><a href="Installing">Installing ArangoDB</a> <ul><li><a href="Installing#wiki-1InstallingLinux">Linux</a>  </li><li><a href="Installing#wiki-1InstallingLinuxPackageManager">Using a Package Manager to install ArangoDB</a> <ul><li><a href="Installing#wiki-1InstallingCentOS">CentoOS</a> </li><li><a href="Installing#wiki-1InstallingDebian">Debian, Linux-Mint, and Ubuntu</a> </li><li><a href="Installing#wiki-1InstallingOpenSUSE">OpenSuSE</a> </li></ul>
</li><li><a href="Installing#wiki-1InstallingMacOSX">Mac OS X</a> <ul><li><a href="Installing#wiki-1InstallingMacOSXHomebrew">Homebrew</a> </li></ul>
</li></ul>
</li></ul>


  

<a name="1InstallingLinux"></a>

## Linux

You can find binary packages for various Linux distributions here:

<tt>[http://www.arangodb.org/repositories/](http://www.arangodb.org/repositories/)</tt>

<a name="1InstallingLinuxPackageManager"></a>

### Using a Package Manager to install ArangoDB

<a name="1InstallingCentOS"></a>

#### CentoOS

Download and import GPG-PublicKey

<pre>wget -O RPM-GPG-KEY-www.arangodb.org http://www.arangodb.org/repositories/PublicKey
rpm --import RPM-GPG-KEY-www.arangodb.org
</pre>

Add a repository file <tt>/etc/yum.repos.d/arangodb.repo</tt>

<pre>[ArangoDB]
name=ArangoDB Repository for CentOS
failovermethod=priority
baseurl=http://www.arangodb.org/repositories/CentOS-6
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-www.arangodb.org
</pre>

Update the repository data:

<pre>yum clean metadata
yum update
</pre>

Search for arangodb:

<pre>yum search arangodb
</pre>

Install arangodb:

<pre>yum install arangodb
</pre>

<a name="1InstallingDebian"></a>

#### Debian, Linux-Mint, and Ubuntu

Download and import GPG-PublicKey

<pre>wget -O RPM-GPG-KEY-www.arangodb.org http://www.arangodb.org/repositories/PublicKey
apt-key add RPM-GPG-KEY-www.arangodb.org
</pre>

Add the corresponding repository in file <tt>/etc/apt/sources.list</tt>: <pre>deb http://www.arangodb.org/repositories Debian-6 main
</pre> or <pre>deb http://www.arangodb.org/repositories LinuxMint-13 main
</pre> or <pre>deb http://www.arangodb.org/repositories Ubuntu-11.10 main
</pre>

Update the repository data:

<pre>aptitude update
</pre>

Now you should be able to search for arangodb:

<pre>aptitude search arangodb
</pre>

In order to install arangodb:

<pre>aptitude install arangodb
</pre>

<a name="1Gentoo"></a>

#### Gentoo

Please use the [portage](https://github.com/mgiken/portage-overlay/tree/master/dev-db/ArangoDB) provided by @mgiken.

<a name="1InstallingOpenSUSE"></a>

#### OpenSuSE

Add the repository as follows:

<pre>zypper addrepo -f -t YUM http://www.arangodb.org/repositories/openSUSE-12.1 ArangoDB
</pre>

Update the repository data:

<pre>zypper refresh
</pre>

Search for arangodb:

<pre>zypper search arangodb
</pre>

Install arangodb:

<pre>zypper install arangodb
</pre>

<a name="1InstallingMacOSX"></a>

## Mac OS X

You can find the MacOSX packages here:

<tt>[http://www.arangodb.org/repositories/MacOSX](http://www.arangodb.org/repositories/MacOSX)</tt>

<a name="1InstallingMacOSXHomebrew"></a>

### Homebrew

If you are using [homebrew](http://mxcl.github.com/homebrew/), then you can install the ArangoDB using <tt>brew</tt> as follows:

<pre>brew install arangodb
</pre>

This will install the current stable version of ArangoDB and all dependencies within your Homebrew tree. Note that the server will be installed as     /usr/local/sbin/arangod


The ArangoDB shell will be install as     /usr/local/bin/arangosh


If you want to install the latest version use:

<pre>brew install --HEAD arangodb
</pre> 


