# awk
Reference: http://www.grymoire.com/Unix/Awk.html
## Built-in Variables
$0: entire line
$1 - $9: Fields seperated by delimiter
FS: Input Field Separator
OFS: Outout Field Separator
NF: Number of Fields Variable
NR: The number of Records (current line) Variable
## Switch case of different match results
```
awk '/exp1/{action1; next} /exp2/ {action2; next} 1'
#1 means the default action, printing the entire line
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

#seq
A good shell utility to generate a range of number
```
for i in $(seq 1 100) 
do
    print $i
done
```
