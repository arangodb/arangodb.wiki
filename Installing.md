# Installing the ArangoDB

<hr>

<ul><li><a href="Installing">Installing the ArangoDB</a> <ul><li><a href="Installing#wiki-1BinaryPackages">Binary Packages</a>  </li><li><a href="Installing#wiki-1PackagesManager">Install ArangoDB by a package manager</a> <ul><li><a href="Installing#wiki-1OpenSUSE">OpenSUSE</a> </li><li><a href="Installing#wiki-1CentOS">CentOS</a> </li><li><a href="Installing#wiki-1Debian">Debian and Ubuntu</a> </li></ul>
</li><li><a href="Installing#wiki-1MacOSX">MacOSX</a> <ul><li><a href="Installing#wiki-1MacOSXHomebrew">MacOSXHomebrew</a> </li></ul>
</li></ul>
</li></ul>



<hr>

 

<a name="1BinaryPackages"></a>

## Binary Packages

You can find various binary packages here:

<tt>[http://www.arangodb.org/repositories/](http://www.arangodb.org/repositories/)</tt>

<a name="1PackagesManager"></a>

## Install ArangoDB by a package manager

<a name="1OpenSUSE"></a>

### OpenSUSE

Add the repository as follows:

<pre> zypper addrepo -f -t YUM http://www.arangodb.org/repositories/openSUSE-12.1 ArangoDB
</pre>

Update repository data:

<pre> zypper refresh
</pre>

Search for arangodb:

<pre> zypper search arangodb
</pre>

Install arangodb:

<pre> zypper install arangodb
</pre>

<a name="1CentOS"></a>

### CentOS

Download and import GPG-PublicKey

<pre> wget -O RPM-GPG-KEY-www.arangodb.org http://www.arangodb.org/repositories/PublicKey
 rpm --import RPM-GPG-KEY-www.arangodb.org
</pre>

Add a repository file <tt>/etc/yum.repos.d/arangodb.repo</tt> <pre> [ArangoDB]
 name=ArangoDB Repository for CentOS
 failovermethod=priority
 baseurl=http://www.arangodb.org/repositories/CentOS-6.2
 enabled=1
 gpgcheck=1
 gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-www.arangodb.org
</pre>

Update repository data:

<pre> yum clean metadata
 yum update
</pre>

Search for arangodb:

<pre> yum search arangodb
</pre>

Install arangodb:

<pre> yum install arangodb
</pre>

<a name="1Debian"></a>

### Debian and Ubuntu

Download and import GPG-PublicKey

<pre> wget -O RPM-GPG-KEY-www.arangodb.org http://www.arangodb.org/repositories/PublicKey
 apt-key add RPM-GPG-KEY-www.arangodb.org
</pre>

Add the repository in file <tt>/etc/apt/sources.list</tt> <pre> deb http://www.arangodb.org/repositories Debian-6.0 main
</pre> or <pre> deb http://www.arangodb.org/repositories Ubuntu-11.10 main
</pre>

Update repository data:

<pre> aptitude update
</pre>

Search for arangodb:

<pre> aptitude search arangodb
</pre>

Install arangodb:

<pre> aptitude install arangodb
</pre>

<a name="1MacOSX"></a>

## MacOSX

You can find MacOSX packages here:

<tt>[http://www.arangodb.org/repositories/MacOSX](http://www.arangodb.org/repositories/MacOSX)</tt>

<a name="1MacOSXHomebrew"></a>

### MacOSXHomebrew

If you are using [homebrew](http://mxcl.github.com/homebrew/), than you can install the ArangoDB using <tt>brew</tt> as follows:

<pre> brew install arangodb
</pre>

This will install the current stable version of ArangoDB within your Homebrew tree.

If you want to install the latest version use:

<pre> brew install --HEAD arangodb
</pre> 


