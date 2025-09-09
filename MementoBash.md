# Memento BASH

## Datasheet

# Bash Programming Cheat Sheet

| Command | Description |
|---------|-------------|
| #!/bin/bash | Specify the script interpreter as Bash |
| echo "Hello, World!" | Print a message to the console |
| VARIABLE_NAME="value" | Declare and assign a variable (no spaces around =) |
| echo $VARIABLE_NAME | Access the value of a variable |
| read variable_name | Get user input and store it in a variable |
| if [ condition ]; then ... fi | Basic if statement syntax |
| if [ "$a" -eq "$b" ]; then ... fi | Check if two numbers are equal (-eq) |
| if [ "$a" == "$b" ]; then ... fi | Check if two strings are equal (==) |
| if [ "$a" != "$b" ]; then ... fi | Check if two strings are not equal (!=) |
| elif [ condition ]; then ... fi | Else-if in conditional statement |
| else ... fi | Else statement |
| for i in {1..5}; do ... done | Basic for loop (numbers from 1 to 5) |
| for i in $(seq 1 5); do ... done | For loop using seq command |
| while [ condition ]; do ... done | Basic while loop |
| break | Exit a loop early |
| continue | Skip the rest of the current iteration in a loop |
| function name() { ... } | Define a function |
| name | Call a function |
| $# | Get the number of arguments passed to a script |
| $0 | Get the name of the script |
| $1, $2, ... | Access script arguments by position ($1 is the first argument) |
| $@ | Access all script arguments as a list |
| $? | Get the exit status of the last command |
| exit 0 | Exit the script with a status code (0 is success) |
| sleep <seconds> | Pause script execution for specified seconds |
| cat file.txt | Display the content of a file |
| > file.txt | Redirect output to a file (overwrite) |
| >> file.txt | Append output to a file |
| < file.txt | Use a file as input to a command |
| | | Pipe the output of one command as input to another |
| ls -l | List files with details |
| grep "pattern" file.txt | Search for a pattern in a file |
| chmod +x script.sh | Make a script executable |
| #!/bin/bash -e | Exit immediately if a command exits with a non-zero status (set -e) |
| #!/bin/bash -x | Print each command before executing it (for debugging) |
| $(command) | Command substitution (store output of a command in a variable) |
|  command  | Alternative command substitution syntax (backticks) |
| && | Run the next command only if the previous one succeeds |
| || | Run the next command only if the previous one fails |
| find . -name "*.txt" | Find files in the current directory matching a pattern |
| wc -l file.txt | Count the number of lines in a file |
| touch file.txt | Create an empty file (or update timestamp if it exists) |
| rm file.txt | Remove a file |
| cp source.txt dest.txt | Copy a file |
| mv oldname.txt newname.txt | Move or rename a file |
| tar -czvf archive.tar.gz /path/to/dir | Create a compressed archive |
| tar -xzvf archive.tar.gz | Extract a compressed archive |
| ps aux | List running processes |
| kill <PID> | Terminate a process by PID |
| ping google.com | Test network connectivity |
| df -h | Show disk space usage |
| du -sh /path/to/dir | Show the size of a directory |
| alias ll="ls -la" | Create a command alias (ll for ls -la) |
| unalias ll | Remove an alias |
| crontab -e | Edit the cron jobs for scheduling commands |
| date | Print the current date and time |



### Playing with Bash
```
array=( "test 1" "test2 2");

for elem in ${!array[*]} ; do
        echo "Key \"${elem}\" : Value : "${array[${elem}]} ;
done
```

```
REPO=('array1' 'array2' 'array3');

for repo in "${REPO[@]}"
do
	echo ${REPO}
done
```

### Playing with colors
```
# Colors
BLACK=$(tput setaf 0)
RED=$(tput setaf 1)
GREEN=$(tput setaf 2)
YELLOW=$(tput setaf 3)
BLUE=$(tput setaf 4)
MAGENTA=$(tput setaf 5)
CYAN=$(tput setaf 6)
NORMAL=$(tput setaf 7)
BOLD=$(tput bold)
RESET=$(tput sgr0)
```

### Playing with emails
send an email in HTML
```
cat file.html | mail -a "MIME-Version: 1.0" -a "Content-Type : text/html" -s "Rapport `hostname`" email@domain.net
```

### Others
* Generate a MAC address
```
echo "DE:AD:BE:EF:$(dd if=/dev/urandom count=1 2>/dev/null | md5sum | sed 's/^\(..\)\(..\)\(..\)\(..\).*$/\1:\2/')"
```
* Create a screencast
```
ffmpeg -f x11grab -y -r 25 -s 1920x1080 -i :0.0 -vcodec libx264 screencast.avi
```

### Bash script with arguments
```
function usage(){
	printf "usage :\n"
	printf "\t-d : database name;\n"
	printf "\t-p : password;\n"
	exit 1;
}

while getopts ":d:p:" o; do
    case "${o}" in
        d)
            d=${OPTARG}
            ;;
        p)
		    p=${OPTARG}
		    ;;
        *)
            usage
            ;;
    esac
done

shift $((OPTIND-1))

if [ -z "${d}" ] || [ -z "${p}" ] ; then
    usage
fi
```

### GREP 

#### find specific characters
cat file.txt
> [toto]
[tata]

grep -F "[" hosts | sed -e 's/\[//g' | sed -e 's/\]//g'
> toto
tata

#### find files created between two dates
> find . -type f -newermt "2014-10-08 10:17:00" ! -newermt "2014-10-08 10:53:00"

#### find with exclude dir
> find . -name "***" -not -path "/mnt/dir"

#### find delete files older than 30 days
> find . -type f -mtime +30 -exec rm {} \;

### Network
#### find public ip
```
curl http://checkip.amazonaws.com/
```

### Sound
#### Create and play sound
```
aptitude update && aptitude install sox libttspico-utils
pico2wave -l fr-FR -w test.wav "bonjour !";
play test.wav
pico2wave -l fr-FR -w test.wav "$`cat test.txt`"
```

### Sed hacks
#### add a line (at line 5) in a file
```
sed -i '5 a\  test' myfile
```

#### (VIm) delete all empty characters
```
%s/^\s*//g
```

### Image
#### reduce the size of an image by 50%
```
convert -quality 50 DSC_6381.jpg thumb/DSC_6381_thumb.jpg
```
#### force resolution
```
mogrify -resize 1024 *.JPG
mogrify -resize 1024x600! *.JPG 
```

#### Create jpg from pdf and reduce for posting on a blog
```
convert -density 300 -colorspace RGB $1 $1.jpg
convert $1.jpg -resize 1024x -quality 75% -density 150 $1.jpg
```

### Icinga2 / Icinga2web
#### Installation
```
- installer apache, php et mysql et nagios-nrpe-plugin
- create database icinga2 ;
- create database icingaweb2 ;
- grant all privileges on icingaweb2.* to icinga2@"localhost" identified by "*****" ;
- grant all privileges on icinga2.* to icinga2@"localhost" identified by "*****" ;
- aptitude install icinga2 icinga2-bin icinga2-ido-mysql
- aptitude install icingaweb2
- usermod -a -G icingaweb2 www-data;
- mysql icingaweb2 < /usr/share/icingaweb2/etc/schema/mysql.schema.sql
- openssl passwd -1 "*********"
- INSERT INTO icingaweb_user (name, active, password_hash) VALUES ('icingaadmin', 1, '$1**********************');
- icingacli setup token create
	The newly generated setup token is: 8***********
	- Go to : http://am-tools-monitoring.allo-media.tech/icingaweb2/setup/
	- icinga2 feature enable ido-mysql
	- icinga2 feature enable command
	- /etc/init.d/icinga2 restart


create user
	- créer l'utilisateur en base de données comme décrit plus haut
	- créer l'utilisateur dans icinga users.conf
	- lui donner accès à l'interface web : /etc/icingaweb2/roles.ini
```

### Encryption
#### encrypt file
```
CRYPTKEY="mykey"
openssl enc -e -aes-256-cbc -in file -out file -pass pass:${CRYPTKEY}
```

### Generate password
```
/usr/bin/makepasswd --count=1 --char=16 --crypt-md5 | awk '{print $1}'
```

### url time response
```
address="www.google.fr"
latency=`httping -c 1 -l -g ${address} | grep "time=" | awk -F "=" {'print $3'} | awk {'print $1'} ;`
echo -n "$latency "
```

### Let's encrypt
#### Installation 
```
mkdir /opt/certbot
cd /opt/certbot
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto
./certbot-auto --install-only
```

#### Generate Certificate
```
cd /opt/eff.org/certbot/venv/bin/
./certbot certonly --server https://acme-v02.api.letsencrypt.org/directory --manual -d '*.domain.com' -d 'domain.com'
```

#### LOOP / CASE
```
for x in `ls`
do
	echo ${x}
done
```

```
case ${choice} in
	1)
		echo "1";
		;;
	2)
		echo "2";
		;;
	*)
		echo "other";
		;;
esac
```

```
exit=x
while [ "${exit}" = "x" ]; do
do
```

```
while (true)
do
	echo "yes"
done
```

#### AWK
##### Count
```
awk '{SUM += $3} END { print SUM}'
```

#### RASP
```
	sudo apt-get update
	sudo apt-get -y install aptitude
	sudo aptitude update
	sudo aptitude safe-upgrade
	sudo aptitude install -y htop cifs-utils vim
	sudo reboot

	.bashrc
		# ADD
		export LS_OPTIONS='--color=auto'

	.vimrc
		:syntax on
		set mouse="a"
```

#### Modify/Increase ulimit for a service (and user /bin/nologin)
```
vi /etc/systemd/system/multi-user.target.wants/[servicename].service
into [SERVICE] section : LimitNOFILE=50000
systemctl daemon-reload
systemctl restart [servicename]
```

#### du hacks
```
du -sch .[!.]* * |sort -h
```

#### ps
```
ps -ylC apache2 --sort:rss
```

##### Processes consuming the most memory
```
    ps -eo pmem,pcpu,pid,args | tail -n +2 | sort -rnk 1 | head
```

##### Most CPU-intensive processes
```
    ps -eo pmem,pcpu,pid,args | tail -n +2 | sort -rnk 2 | head
```

#### GlusterFS
we need 2 servers and 1 client
- glusterfs1
- glusterfs2
- glusterfs-client

example : each server owns 20Go (sda) and 50G (sdb1)
```
aptitude install -y cryptsetup
cfdisk /dev/sdb
pvcreate /dev/sdb1
vgcreate vg /dev/sdb1
lvcreate -L 49G -n lvdata vg  -- works with 21T
cryptsetup -y --cipher aes-cbc-essiv:sha256 --key-size 256 luksFormat /dev/vg/lvdata
cryptsetup luksOpen /dev/vg/lvdata glusterfs
mke2fs -t ext4 -L glusterfs /dev/mapper/glusterfs
mkdir /glusterfs-file
mount -v /dev/mapper/glusterfs /glusterfs-file/
```

after a reboot : 
```
cryptsetup luksOpen /dev/vg/lvdata glusterfs
mount -v /dev/mapper/glusterfs /glusterfs-file/
```

glusterfs installation and configuration

```
aptitude install -y glusterfs-server

systemctl start glusterd
systemctl enable glusterd
gluster volume create replicated-vol01 replica 2 transport tcp glusterfs1:/glusterfs-file glusterfs2:/glusterfs-file force
gluster volume start vol01
```

on client :

```
apt install glusterfs-client -y
mkdir -p /mnt/glusterfs
mount -t glusterfs glusterfs2:/vol01 /mnt/glusterfs #or glusterfs1
```

glusterfs command : 
```
gluster pool list
gluster peer status
gluster volume heal replicated-vol01 info
gluster volume reset-brick replicated-vol01 glusterfs2:/glusterfs-file start
gluster volume sync glusterfs1:/glusterfs-file replicated-vol01
```

if one server fails : 
```
reboot
systemctl stop glusterd
cryptsetup luksOpen /dev/vg/lvdata glusterfs
mount -v /dev/mapper/glusterfs /glusterfs-file/
systemctl start glusterd
```
and check with : 
```
gluster volume heal replicated-vol01 info
```

### floppy: error 10 while reading block 0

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

### Rabbitmq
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

### Create logical RAID (software)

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

### Convert an audio file in mp3

```
ffmpeg -i test.wav -acodec mp3 test.mp3
ffmpeg -i test.wav -acodec mp3 -ab 64k test.mp3  # Bitrate : 64k
```

### HAPROXY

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
