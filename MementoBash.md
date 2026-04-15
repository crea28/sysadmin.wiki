# Memento BASH

## Datasheet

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


## Examples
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

### Generate password
```
/usr/bin/makepasswd --count=1 --char=16 --crypt-md5 | awk '{print $1}'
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