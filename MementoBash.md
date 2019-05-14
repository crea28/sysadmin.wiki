### Playing with Bash
```
array=( "test 1" "test2 2");

for elem in ${!array[*]} ; do
        echo "Key \"${elem}\" : Value : "${array[${elem}]} ;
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

### Image
#### reduce the size of an image by 50%
```
convert -quality 50 DSC_6381.jpg thumb/DSC_6381_thumb.jpg
```
