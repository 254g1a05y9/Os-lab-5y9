# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](images/%25D.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](images/%25D.png)


```bash
# 3. Display time only
date +%T
```

# Output:
![Time](images/%25T.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](images/%25Y.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](images/%25H.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](images/cal.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Calendar](images/year.png)

```bash
# 8. Display calendar of a specific month and year
cal 12 2026
```

# Output:
![Month Calendar](images/cal%20month.png)

```bash
# 9. Display all logged-in users
who

```bash
# 10. Display current user details
who am i
```

# Output:
![Who Am I](images/whoami.png)

```bash
# 11. Display terminal name
tty
```
# Output:
![TTY](images/TTY.png)

```bash
# 12. Display operating system
uname
```

# Output:
![Uname](images/uname%20(2).png)

```bash
# 13. Display kernel version
uname -r
```

# Output:
![Kernel Version](images/uname-r.png)

```bash
# 14. Display node name
uname -n
```

# Output:
![Node Name](images/uname%20-n.png)

```bash
# 15. Display given text
echo "Hello World"
```

# Output:
![Echo](images/echo%20swapna.png)

```bash
# 16. Display home directory
echo $HOME
```

# Output:
![Home](images/$home.png)

```bash
# 17. Basic calculator
bc
```

# Output:
![Calculator](images/bc.png)

```bash
# 18. Print a file
lp file1
```

# Output:
![LP](images/lp%20link.png)
```bash
# 20. Display command history
history
```

# Output:
![History](images/history.png)

```bash
# 21. Exit
exit
```
## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd
```

# Output:
![PWD](images/pwd.png)

```bash
# 23. Create a directory
mkdir dir
```

# Output:
![Mkdir](images/pwd.dir.png)

```bash
# 24. Create multiple directories
mkdir dir1 dir2
```

# Output:
![Multiple Directories](images/mkdir.%20copy.png)

```bash
# 25. Change directory
cd subdir
```

# Output:
![CD](images/mkdir..png)

```bash
# 26. Switch to home directory
cd
```

# Output:
![Home Directory](/images/cd.png)

```bash
# 27. Switch to root directory
cd /
```
![cd](images/cd...png)

```bash
# 28. Move to parent directory
cd ..
```
![cd](images/cd...png)

# Output:
![Parent Directory](images/cd.png)

```bash
# 29. Remove empty directory
rmdir subdir
```

# Output:
![Rmdir](images/rmdir.png)
```
## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1
```

# Output:
![Create File](images/cat%20name.png)

```bash
# 31. Display file contents
cat file1
```

# Output:
![Display File](images/cat%20swapna.png)

```bash
# 32. Append contents to a file
cat >> file1
```

# Output:
![Append File](images/cp1.txt.png)

```bash
# 33. Copy a file
cp file1 file2
```
![cp](images/cp1.txt%20copy.png)
```bash
# 34. Copy with confirmation
cp -i file1 file2
```
![cp](images/lp%20link.png)
```bash
# 35. Copy directory recursively
cp -r dir1 dir2
```
![cp](images/ls%20f.png)
```bash
# 36. Rename a file
mv file1 file2
```
![mv](images/mk%20d.png)
```bash
# 37. Move multiple files to a directory
mv f1 f2 f3 dir
```
![mvr](images/mkdir.%20copy.png)
```bash
# 38. Remove a file
rm file1
```
```bash
# 39. Remove all non-hidden files
rm *
```

```bash
# 40. Remove files and directories recursively
rm -r *
```
```bash
# 41. List files and directories
ls
```
```bash
# 42. Check a file or directory
ls file1
```
```bash
# 43. List files matching a pattern
ls name*

```
![name](images/ls%20copy.png)
```bash
# 44. List hidden files
ls -a
```
![ls](images/ls-a.png)
```bash
# 45. List directory contents in columns
ls -x dir

```
![lsx](images/ls%20f.png)

```bash
# 46. Recursive listing
ls -R
```
![ls](images/lsr.png)
```bash
# 47. Long listing
ls -l
```
![ls](images/ls%20l.png)
```bash
# 48. Compare two files
cmp file1 file2
```
```bash
# 49. Count lines, words and bytes
wc file1
```

```bash
# 50. Change file permissions
chmod 740 file1
```
### output
```
![chmod](images/mk%20d.png)


## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.