# Unix commands for interacting with the cluster
Login

	ssh mroman01@login.cluster.tufts.edu

See paths where network drives are mounted

	df -H

Copy a file to storage

	scp script.py mroman01@login.cluster.tufts.edu:/cluster/tufts/perseus_arabic/

# Getting data and scripts on the cluster

rsync for data
github for scripts

# Rsync back-up agent form creds

URL: login.cluster.tufts.edu
Folder: cluster/tufts/perseus_arabic
UserId: mroman01
Library: 2( SCP )

# Setup symbolic link for rsync

Path to network storage where data is stored.

	/cluster/tufts/perseus_arabic

Path in home directory that will map to network storage path.

	/cluster/home/roman01/cluster/tufts/perseus_arabic

Create symbolic link to make this happen.

	ln -s /cluster/tufts/perseus_arabic /cluster/home/roman01/cluster/tufts/perseus_arabic



# Cluster restrictions

* all cluster login access is via the login headnode
* all compute nodes follow a naming convention
* all user jobs destined for compute nodes are submitted via slurm commands
* allow approximate 2-week turn around for software requests
* Cluster does not export file systems to user desktops
* Cluster does not support Virtual Machine instances
* Cluster quality of service is managed through slurm
* idle nodes are scheduled by slurm
* no access to 10Gig Ethernet network hardware or software
* no alternative linux kernels other than the current REDHAT version
* no user ability to reboot node(s)
* no user contributed direct connect storage such as usb memory, or external disks
* no user cron or at access
* no user machine room access to cluster hardware
* no user root access
* no user servers/demons such as: HTTP(apache), FTP. etc.

# How to use slurm.

Slurm is the clusters job queuing system.

Official software site
http://slurm.schedmd.com/

YouTube introduction to software
https://www.youtube.com/watch?v=NH_Fb7X6Db0&feature=relmfu

Tufts internal Slurm documentation with calendar of classes
https://wikis.uit.tufts.edu/confluence/display/TuftsUITResearchComputing/slurm

# Python

lib directory

	/opt/shared/python/

# Support

Documentation

	http://go.tufts.edu/cluster

Talk with a person

	cluster-support@tufts.edu

# TODO: Modify script to use config for easily switching between cluster and local

Separate config from script

	script.py
	config.py

Config pseudo code

	cluster
		mainFolder: D:/...
	
	local
		mainFolder: /cluster/tufts/perseus_arabic

Should be able to run like so

	python script.py cluster
