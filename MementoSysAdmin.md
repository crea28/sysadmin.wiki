# Memento SysAdmin

# Network
## find public ip
```
curl http://checkip.amazonaws.com/
```

# Admin
## Modify/Increase ulimit for a service (and user /bin/nologin)
```
vi /etc/systemd/system/multi-user.target.wants/[servicename].service
into [SERVICE] section : LimitNOFILE=50000
systemctl daemon-reload
systemctl restart [servicename]
```

## du hacks
```
du -sch .[!.]* * |sort -h
```

## ps
```
ps -ylC apache2 --sort:rss
```

## Processes consuming the most memory
```
    ps -eo pmem,pcpu,pid,args | tail -n +2 | sort -rnk 1 | head
```

## Most CPU-intensive processes
```
    ps -eo pmem,pcpu,pid,args | tail -n +2 | sort -rnk 2 | head
```

## floppy: error 10 while reading block 0

if you see this into logs : 

```

kernel: [94077.330725] floppy: error 10 while reading block 0
kernel: [94241.009510] print_req_error: I/O error, dev fd0, sector 0
```

do : 
```
echo "blacklist floppy" > /etc/modprobe.d/blacklist-floppy.conf
rmmod floppy
sudo update-initramfs -u
```

## Rabbitmq
set value into production server

```
sudo -i
rabbitmqctl eval 'application:get_env(rabbit, heartbeat).'
{ok,60}
rabbitmqctl eval 'application:set_env(rabbit, heartbeat, 1800).'
ok
rabbitmqctl eval 'application:get_env(rabbit, heartbeat).'
{ok,1800}
```

## Create logical RAID (software)

2 disk with / and swap partition
create a RAID 0 with 4 disques

```
Disk /dev/sda: 5,5 TiB, 6001175126016 bytes, 11721045168 sectors
Disk /dev/sdb: 5,5 TiB, 6001175126016 bytes, 11721045168 sectors
Disk /dev/sdc: 5,5 TiB, 6001175126016 bytes, 11721045168 sectors
Disk /dev/sdd: 5,5 TiB, 6001175126016 bytes, 11721045168 sectors

Device     Start         End     Sectors  Size Type
/dev/sda1   2048 11721045134 11721043087  5,5T Linux filesystem


cfdisk /dev/sdc pour créer sdc1, etc ... 
mdadm --create /dev/md1 --level=0 --raid-devices=4 /dev/sda1 /dev/sdb1 /dev/sdc1 /dev/sdd1

root@tpl:~# modprobe raid0
root@tpl:~# modprobe md

mdadm --detail /dev/md1 to check
mkfs.ext4 /dev/md0
mkdir -p /data
/etc/fstab : 	
/dev/md1        /data   ext4    defaults        0       0

```

## HAPROXY

Specific search by IP (count)

```
awk '
{
    req = ""; srv = ""; code = "";
    if (match($0, /haproxy_httpRequest="[^"]*"/)) req = substr($0, RSTART, RLENGTH);
    if (match($0, /haproxy_serverName="[^"]*"/)) srv = substr($0, RSTART, RLENGTH);
    if (match($0, /haproxy_statusCode="[^"]*"/)) code = substr($0, RSTART, RLENGTH);
    if (req != "" && srv != "" && code != "") count[req " " srv " " code]++;
}
END {
    for (i in count) print count[i], i;
}' log | sort -nr
```


# Disk NTFS (dmesg log)
> [] ntfs3: sdb2: It is recommened to use chkdsk.
[] ntfs3: sdb2: volume is dirty and "force" flag is not set!

To repair : 
> ntfsfix /dev/sdb2
> ntfsfix -d /dev/sdb2
