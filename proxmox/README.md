# TLDR
- Install proxmox using bootable disk
- Ceph
	- Install using UI
		- Check DNS in each node
			- Affects `apt update`
		- Run Post install script to diable enterprise repos
	- Setup VM, Container storage - OSD, Monitor, Manager, Pool
	- Setup ISO, template storage - CephFS
		- Setup Metadata servers ON EACH NODE
			- Node > Ceph > CephFS > Metadata servers > Create
		- After metadata servers are up, click `Create CephFS`
			- Set content as 
# Bootable disk
```
sudo dd bs=1M conv=fdatasync if=./proxmox-ve_8.4-1.iso of=/dev/sdb
```

```
apt update && apt upgrade

apt install net-tools
```

- Add ceph cluster ips to `/etc/hosts`
```/etc/hosts
127.0.0.1 localhost.localdomain localhost
# 10.0.0.1x node-x.homelab.stack node-x
10.0.1.11 node-1.ceph-cluster
10.0.1.12 node-2.ceph-cluster
10.0.1.13 node-3.ceph-cluster

...
```

- Add ceph cluster ip to `/etc/network/interfaces`
```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
        address 10.0.0.11/24
        gateway 10.0.0.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0

iface wlp0s20f3 inet manual

auto vmbr0:1
iface vmbr0:1 inet static
        address 10.0.1.11/24


source /etc/network/interfaces.d/*

```
- Add ceph cluster ip to `/etc/network/interfaces` (may or may not work)
```/etc/network/interfaces
...
# Ceph cluster IP
post-up ip addr add 10.0.1.1x/24 dev vmbr0
pre-down ip addr del 10.0.1.1x/24 dev vmbr0

...
```

`systemctl restart networking`
# Post install script
- Disable subscription nag on UI, enable community repos
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```
https://community-scripts.github.io/ProxmoxVE/scripts?id=post-pve-install
https://www.reddit.com/r/Proxmox/comments/1aja87i/proxmox_aptupdate_unauthorized_not_signed/
# Cluster setup 
[Proxmox 8 Cluster with Ceph Storage configuration ](https://www.youtube.com/watch?v=-qk_P9SKYK4&ab_channel=VirtualizationHowto)

- On first node
	- `node-x > Datacenter > Cluster > Create Cluster`
	- After cluster is created, copy `Join Information`
- On the rest of the nodes
	- `node-x > Datacenter > Cluster > Join Cluster`
	- Paste `Join Information`



# Ceph
- Cluster documentation: https://pve.proxmox.com/wiki/Deploy_Hyper-Converged_Ceph_Cluster
- Ceph Administration: https://docs.redhat.com/en/documentation/red_hat_ceph_storage/4/html/administration_guide/understanding-process-management-for-ceph
- Version: Squid
- No subscription
## Steps 
- In each node; Dataceneter > Ceph > Install
- Change `/etc/ceph/ceph.conf`;
```/etc/ceph/ceph.conf
[global]
        auth_client_required = cephx
        auth_cluster_required = cephx
        auth_service_required = cephx
        cluster_network = 10.0.1.0/24
        fsid = 6b3c8162-e20a-4404-9591-569f24ffdfa0
        mon_allow_pool_delete = true
        mon_host = 10.0.0.11 10.0.0.12 10.0.0.13
        ms_bind_ipv4 = true
        ms_bind_ipv6 = false
        ms_tcp_nodelay = true
        ms_tcp_rcvbuf = 65536
        osd_op_threads = 4
        osd_pool_default_min_size = 2
        osd_pool_default_size = 3
        public_network = 10.0.0.0/24
        
        # Performance improvements
		osd_pool_default_pg_num = 128
		osd_pool_default_pgp_num = 128
		
		# Network optimizations
		ms_tcp_nodelay = true
		ms_tcp_rcvbuf = 65536
		
		# OSD optimizations
		osd_op_threads = 8
		osd_disk_threads = 4
		osd_recovery_max_active = 3
		osd_max_backfills = 1
```

- For each node, create;
	- Monitor
		- The Ceph Monitor (MON) [5] maintains a master copy of the cluster map. For high availability, you need at least 3 monitors. One monitor will already be installed if you used the installation wizard. You won’t need more than 3 monitors, as long as your cluster is small to medium-sized. Only really large clusters will require more than this.
	- Manager 
		- The Manager daemon runs alongside the monitors. It provides an interface to monitor the cluster. Since the release of Ceph luminous, at least one ceph-mgr [6] daemon is required.
	- OSD
		- Ceph Object Storage Daemons store objects for Ceph over the network. It is recommended to use one OSD per physical disk.
	- Pool (In one node, will be activated across the rest)
		- A pool is a logical group for storing objects. It holds a collection of objects, known as Placement Groups (PG, pg_num).
	
## Ceph - VM, Container storage setup
[Proxmox 8 Cluster with Ceph Storage configuration ](https://www.youtube.com/watch?v=-qk_P9SKYK4&ab_channel=VirtualizationHowto)
[Setting up Proxmox CLUSTER and STORAGE (Local, ZFS, NFS, CEPH) | Proxmox Home Server Series ](https://www.youtube.com/watch?v=a7OMi3bw0pQ&ab_channel=MRP)
https://www.starwindsoftware.com/blog/proxmox-ve-configure-a-ceph-storage-cluster/

# CephFS - ISO, template storage
- CephFS 
	- Ceph also provides a filesystem, which runs on top of the same object storage as RADOS block devices do. 
	- A Metadata Server (MDS) is used to map the RADOS backed objects to files and directories, allowing Ceph to provide a POSIX-compliant, replicated filesystem. 
	- This allows you to easily configure a clustered, highly available, shared filesystem. 
	- Ceph’s Metadata Servers guarantee that files are evenly distributed over the entire Ceph cluster. 
	- As a result, even cases of high load will not overwhelm a single host, which can be an issue with traditional shared filesystem approaches, for example NFS.
- Metadata Server (MDS)
	- CephFS needs at least one Metadata Server to be configured and running, in order to function.
- node > Ceph > CephFS > Metadata Servers > Create for each node
- node > Ceph > CephFS > Create CephFS
[Highly Available Storage in Proxmox - Ceph Guide](https://www.youtube.com/watch?v=2Q-iTwNfIoo&ab_channel=Jim%27sGarage)


# Reinstall
## Formatting ceph disks
```
ceph-volume lvm zap /dev/sda --destroy
```

```
dd if=/dev/zero of=/dev/sda bs=1M count=100
```

- secure erase, writing random bytes to every block on the drive
```
dd if=/dev/urandom of=/dev/sda bs=1M status=progress
```

https://www.jeffgeerling.com/blog/2023/htgwa-how-completely-erase-hard-drive-linux
https://www.linuxstart.com/ubuntu-wipe-hard-drive/
https://askubuntu.com/questions/517354/terminal-method-of-formatting-storage-drive

## Removing ceph monitors
```
root@node-2:~# ls /var/lib/ceph/mon/
ceph-node-2
root@node-2:~# systemctl stop ceph-mon@node-2.service 
root@node-2:~# systemctl disable ceph-mon@node-2.service 
Removed "/etc/systemd/system/ceph-mon.target.wants/ceph-mon@node-2.service".
root@node-2:~# ls /var/lib/ceph/mon/
ceph-node-2
root@node-2:~# rm -r /var/lib/ceph/mon/ceph-node-2/

```

https://forum.proxmox.com/threads/cant-destroy-or-create-ceph-monitor.87948/

# VM Setup
## VM creation
[ Virtualize Ubuntu Server with Proxmox VE ](https://www.youtube.com/watch?v=YR9SNDD8WB4&ab_channel=TechnoTim)

## Setting Ubuntu static IP
### During installation
- IPv 4 method: Manual
- Subnet: 10.0.0.0/24
- Address: 10.0.0. xx
- Gateway: 10.0.0.1 `
- Name Servers: 1.1.1.1, 8.8.8.8, 8.8.4.4
- Search Domains:

### CLI
```
sudo nano /etc/netplan/00-netcfg.yaml
```

```/etc/netplan/00-netcfg.yaml
network:
	version: 2
	renderer: networkd
	ethernets:
		ens18:
			dhcp4: false
			addresses:
				- 10.0.0.241/24
			routes:
				- to: default
				  via: 10.0.0.1
			nameservers:
				addresses:
					- 1.1.1.1
					- 8.8.8.8
					- 8.8.4.4
```

https://unix.stackexchange.com/questions/681220/netplan-generate-gateway4-has-been-deprecated-use-default-routes-instead
https://documentation.ubuntu.com/server/explanation/networking/configuring-networks/

## Profile config
- Name: support
- Server name: master-x / worker-x
- Username: support
- Password: ********
## Changing hostname
```
sudo hostnamectl set-hostname <new-hostname>
```
https://phoenixnap.com/kb/ubuntu-20-04-change-hostname


# Possible issues

### Ceph error on node reboot
#### failed to mount /mnt/pve/cephfs
- on node-x, cephfs fails to mount when node or cluster reboots
- [Fix](https://docs.redhat.com/en/documentation/red_hat_ceph_storage/4/html/administration_guide/understanding-process-management-for-ceph)
```
ceph fs status # Check cephfs staus on the nodes

systemctl restart ceph-mon@MONITOR_HOST_NAME # Run on node where cephfs status is ok 
# Replace MONITOR_HOST_NAME with the name of the Ceph Monitor node. 

```
### No access after nodes join cluster
- renew the certificates and restart pveproxy service by
```
rm /etc/pve/priv/pve-root*
pvecm updatecerts --force
systemctl restart pveproxy.service
```
https://forum.proxmox.com/threads/after-cluster-activation-no-web-access-to-node.123823/

### Proxmox webui inaccessible, pveproxy stuck starting
```
ps xaf | grep pmxcfs

kill -9 <PID>
```
https://forum.proxmox.com/threads/pveproxy-stuck.102607/

```
pvecm updatecerts
```

### Mouting sata ssd for shared storage
```
pvcreate /dev/sda
vgcreate ssd /dev/sda
```
- At this point you can go into the Proxmox GUI, Datacenter -> Storage -> Add: LVM, and you will see your volume group show up in the drop down menu.
https://forum.level1techs.com/t/adding-a-second-hdd-to-proxmox/116019

### Removing logical volume, volume group and physical volume
That screen shows the Volume Group. But you need to work your way up to it in order for you to remove it.

Warning! You will lose anything in the specified Logical Volumes, Volume Groups, Physical Volumes if you follow this information. Be sure to back up anything you want to keep.

```
lvdisplay
lvremove
vgdisplay
vgremove
pvdisplay
pvremove
```


`lvdisplay`
- Check to see if you have nay volume's still in that group

`lvremove (nameofvolume`)
- This will remove that volume

`vgdisplay`
-Check to make sure your volume you want to remove is there

`vgremove (nameofvolumegroup)`
- Refresh the page, if it still not there you may need to run

`pvdisplay`
- Check to see if your Physical Volume is there

`pvremove /dev/sdxxxxx`
- There can't be any active Volume Groups

https://forum.proxmox.com/threads/cannot-delete-lvm-volume-group.80567/



### Removing node
[Proxmox Remove Node from Cluster](https://www.youtube.com/watch?v=xnmlFuMtWL8&ab_channel=PhasedLogixITServices)
https://dzone.com/articles/how-to-remove-node-from-proxmox-cluster
https://forum.proxmox.com/threads/remove-node-from-cluster-datacenter-after-physically-removing-the-device.139006/

### APT not working
- Try pinging google.com and not 8.8.8.8 If that fails then it’s definitely dns
- if it does fail; in the web gui: Datacenter>Node>System>Dns
- set accordingly. if you dont know try server1 as 1.1.1.1, server2 as 8.8.8.8
https://forum.proxmox.com/threads/apt-get-update-not-working.152834/
https://www.reddit.com/r/Proxmox/comments/18ksrlz/hi_i_am_very_new_to_proxmox_not_sure_what_is/
### Ceph causing   crashes
- On nodes;
```/etc/hosts
127.0.0.1 localhost.localdomain localhost
# 10.0.0.1x node-x.homelab.stack node-x
10.0.1.11 node-1.ceph-cluster
10.0.1.12 node-2.ceph-cluster
10.0.1.13 node-3.ceph-cluster

...
```

```/etc/network/interfaces
...
# Ceph cluster IP
post-up ip addr add 10.0.1.1x/24 dev vmbr0
pre-down ip addr del 10.0.1.1x/24 dev vmbr0

...
```

`systemctl restart networking
`

```/etc/ceph/ceph.conf
[global]
        auth_client_required = cephx
        auth_cluster_required = cephx
        auth_service_required = cephx
        cluster_network = 10.0.1.0/24
        fsid = 6b3c8162-e20a-4404-9591-569f24ffdfa0
        mon_allow_pool_delete = true
        mon_host = 10.0.0.11 10.0.0.12 10.0.0.13
        ms_bind_ipv4 = true
        ms_bind_ipv6 = false
        ms_tcp_nodelay = true
        ms_tcp_rcvbuf = 65536
        osd_op_threads = 4
        osd_pool_default_min_size = 2
        osd_pool_default_size = 3
        public_network = 10.0.0.0/24
        
        # Performance improvements
		osd_pool_default_pg_num = 128
		osd_pool_default_pgp_num = 128
		
		# Network optimizations
		ms_tcp_nodelay = true
		ms_tcp_rcvbuf = 65536
		
		# OSD optimizations
		osd_op_threads = 8
		osd_disk_threads = 4
		osd_recovery_max_active = 3
		osd_max_backfills = 1

[client]
        keyring = /etc/pve/priv/$cluster.$name.keyring

[client.crash]
        keyring = /etc/pve/ceph/$cluster.$name.keyring

[mds]
        keyring = /var/lib/ceph/mds/ceph-$id/keyring

[mds.node-1]
        host = node-1
        mds_standby_for_name = pve

[mds.node-2]
        host = node-2
        mds_standby_for_name = pve

[mds.node-3]
        host = node-3
        mds_standby_for_name = pve

[mon.node-1]
        public_addr = 10.0.0.11

[mon.node-2]
        public_addr = 10.0.0.12

[mon.node-3]
        public_addr = 10.0.0.13

```


`systemctl restart ceph-mon@node-x`

## eno1: Detected Hardware Unit Hang:
- Issue: TCP checksum offloading from CPU to Intel NIC (driver: e1000e)
	```
	ethtool -i eno1
	ethtool -K eno1 tx off rx off
	```

- https://medium.com/@pattapongj/how-to-fix-network-issues-after-upgrading-proxmox-from-7-to-8-and-encountering-the-r8169-error-d2e322cc26ed
- https://forum.proxmox.com/threads/networking-issues-pve8.129742/#post-571159
- Soln: 
	- https://forum.proxmox.com/threads/e1000e-eno1-detected-hardware-unit-hang.59928/post-773456
	- https://forum.proxmox.com/threads/e1000e-eno1-detected-hardware-unit-hang.59928/post-378352
