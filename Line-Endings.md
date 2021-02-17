To search all `.csv` files that contain CRLF line endings (`^M`) do:
```
for i in $(grep -IURl --color --include="*.csv" --exclude-dir=".git" "^M" .); do echo $i; done
```