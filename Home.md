# Welcome to the Vagrant wiki!
------------------------------------------------------------------------
## Purpose:
This wiki mainly covers instruction from installing Vagrant, VirtualBox, Working Directory for Vagrant, VagrantFile etc
------------------------------------------------------------------------
## My Environments:
### Local Machine Overview:
All the steps and instructions are performed on my below local machine.
* Model Name:	MacBook Pro
* System Version:	OS X EL Capitan (10.11.6)
* Kernel Version:	Darwin 15.6.0
* Processor Name:	Intel Core i5
* Processor Speed:	2.7 GHz
* Number of Processors:	1
* Total Number of Cores:	2
* L2 Cache (per Core):	256 KB
* L3 Cache:	3 MB
* Memory:	8 GB

```
DhakalComputerID:Vagrant DhakalUserID$ uname -a
Darwin DhakalCOmputerID 15.6.0 Darwin Kernel Version 15.6.0: Mon Aug 29 20:21:34 PDT 2016; root:xnu-3248.60.11~1/RELEASE_X86_64 x86_64
DhakalComputerID:Vagrant DhakalUserID$
```
------------------------------------------------------------------------
## Download and Install Vagrant and Virtual Box:
Download below on your machine (In my case i used MAC OS X)
* Virtual Box: https://www.virtualbox.org/wiki/Downloads
* Vagrant: https://www.vagrantup.com/downloads.html 
------------------------------------------------------------------------

## Working Directory and VagrantFile.
* Create a directory where you can initialize vagrant.
* Perform “vagrant init” which will create “Vagrantfile”. This is the default file which needs editing so that we can configure it. This is created where you performed “vagrant init”

My working Directory is: 
```
DhakalComputerID:Vagrant DhakalUserID$ pwd
/Users/DhakalUserID/Documents/OneDrive - DhakalCompanyName/Work_Related/Common/Vagrant
```

Content of the VagrantFile (after edited):
```

# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|

  config.vm.define "dhakal" do |dhakal|
    dhakal.vm.box = "ubuntu/trusty64"
    # GOt it from https://app.vagrantup.com/boxes/search
    dhakal.vm.hostname = "dhakal"
    #Inside the OS hostname.
    dhakal.vm.network "private_network", ip: "192.168.33.10"
  end

  config.vm.define "dhakalweb" do |dhakalweb|
    dhakalweb.vm.box = "ubuntu/trusty64"
    # Got it from https://app.vagrantup.com/boxes/search
    dhakalweb.vm.hostname = "dhakalweb"
    #Inside the OS hostname.
    dhakalweb.vm.network "private_network", ip: "192.168.33.20"
  end

end
```
------------------------------------------------------------------------
## Vagrant Status, SSH Server

```
DhakalComputerID:Vagrant DhakalUserID$ vagrant status
Current machine states:

dhakal                    running (virtualbox)
dhakalweb                 running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
DhakalCOmputerName:Vagrant DhakalUserID$ vagrant ssh dhakal
Welcome to Ubuntu 14.04.5 LTS (GNU/Linux 3.13.0-145-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue May  1 20:39:39 UTC 2018

  System load:  0.96              Processes:           83
  Usage of /:   3.6% of 39.34GB   Users logged in:     0
  Memory usage: 27%               IP address for eth0: 10.0.2.15
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

0 packages can be updated.
0 updates are security updates.

New release '16.04.4 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


vagrant@dhakal:~$ uname -a
Linux dhakal 3.13.0-145-generic #194-Ubuntu SMP Thu Apr 5 15:20:44 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
vagrant@dhakal:~$ 
```
------------------------------------------------------------------------
