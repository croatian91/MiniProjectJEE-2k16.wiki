# How to permute lat and long from the geoflar-departements.csv file.

***
### In gedit for those on ubuntu gnome (similar in others text editors), 

1. Find and replace. Check regular expression
2. In Find input, fill with `POINT\((\d+.\d+)\s(\d+.\d+)\)`
3. In Replace with, fill with `POINT(\2 \1)`