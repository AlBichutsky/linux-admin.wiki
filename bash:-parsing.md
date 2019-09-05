#### Распарсить определенную строку файла `f.txt`, разделенную '|' и вывести значение каждой секции в переменную:

f.txt
```
4/4/4/4/4/4 | 4/4/4/4/4/4 | 4/4/4/4/4/4
0/0/0/0/a/0 | 0/0/0/0/b/0 | 0/0/0/0/c/0
8/8/8/8/8/8 | 8/8/8/8/8/8 | 8/8/8/8/8/8
8/8/8/8/8/8 | 8/8/8/8/8/8 | 8/8/8/8/8/8
```
## Решение 1:

extract.bash
```
file=$1
target_line=2

# get the n-th line
# https://stackoverflow.com/questions/6022384/bash-tool-to-get-nth-line-from-a-file
line=$(cat $file | head -n $target_line | tail -1)

# get the n-th field on a line, using delimiter '|'
var1=$(echo $line | cut --delimiter='|' --fields=1)
echo $var1
var2=$(echo $line | cut --delimiter='|' --fields=2)
echo $var2
var3=$(echo $line | cut --delimiter='|' --fields=3)
echo $var3
```
aaand:
$ ./extract.bash f.txt
```
0/0/0/0/a/0
0/0/0/0/b/0
0/0/0/0/c/0
```

## Решение 2
Записываем значение каждой секции в переменные: a,b,c
```
read a b c <<< $(awk -F'|' 'NR==2{print $1 $2 $3}' f.txt)
echo $a
echo $b
echo $c
```
