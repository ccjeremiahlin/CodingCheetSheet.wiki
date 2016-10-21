# awk
Reference: http://www.grymoire.com/Unix/Awk.html
## Built-in Variables
$0: entire line
$1 - $9: Fields seperated by delimiter
FS: Input Field Separator
OFS: Outout Field Separator
NF: Number of Fields Variable
NR: The number of Records (current line) Variable
## invert match 
```
awk '!/total/ {print}'
```
## Switch case of different match results
```
awk '/exp1/{action1; next} /exp2/ {action2; next} 1'
#1 means the default action, printing the entire line

awk '/exp1|exp2|exp3/ {action;}'
```
## Change delimiter
```
awk -F, 
```
## Regular Expressions
Two operators are used to compare strings to regular expressions:

~ Matches
!~ Doesn't match
ex:
  work !~ /START/
  num ~ /(one|two|three)/

## if statement juxtaposed with regex matching
flow control should be surrounded by {} 
```
cat /click/srcr2/es0/stats_xml  | awk '/5B:01/ {set=1} {if(set==1){print}} /<\/entry>/ {set=0;}'
```

## reformat using awk
```
cat /proc/slabinfo | awk 'BEGIN{ OFS=" "}; {$1=$1; print $0}'
```

#xargs
Reference: www.thegeekstuff.com
```
$ ls
one.c  one.h  two.c  two.h something.c

$ find . -name "*.c" -print0 | xargs -0 rm -rf

$ ls
one.h  two.h
```

```
$ find . -name '*.c' | xargs grep 'stdlib.h'
./tgsthreads.c:#include
./valgrind.c:#include
./direntry.c:#include
./xvirus.c:#include
./temp.c:#include
```

#grep 

-v, --invert-match

#seq
A good shell utility to generate a range of number
```
for i in $(seq 1 100) 
do
    print $i
done
```

#shift
Checking for optional arguments
```
#!/bin/sh

usage() {
	echo `basename $0`: ERROR: $* 1>&2
	echo usage: `basename $0` '[-a] [-b] [-c] [-o file] 
		[file ...]' 1>&2
	exit 1
}

a= b= c= o=

while :
do
    case "$1" in
	-a) a=1;;
	-b) b=1;;
	-c) c=1;;
	-o) shift; o="$1";;
	--) shift; break;;
	-*) usage "bad argument $1";;
	*) break;;
    esac
    shift
done
# rest of script...

```