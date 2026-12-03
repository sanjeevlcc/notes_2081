# Unit VI: Fundamentals of Shell Programming (Quick Notes)

---

## 6.1 Basics of Shell Programming

- **Shell** = program that takes your commands and passes them to the kernel (command interpreter).
- **Shell script** = a text file with a list of commands, run line by line. Used for automation (backups, installs, monitoring).

**First script:**
```bash
#!/bin/bash
# hello.sh
echo "Hello, World!"
```
```bash
chmod +x hello.sh      # make executable
./hello.sh             # run
bash hello.sh          # or run without chmod
```

- `#!/bin/bash` = **shebang**, tells which shell runs the script
- `#` = comment

---

## 6.2 Types of Shells in Linux

| Shell | Full name | Command |
|---|---|---|
| `sh` | Bourne Shell (original) | `sh` |
| `bash` | Bourne Again Shell (default in most Linux) | `bash` |
| `csh` | C Shell | `csh` |
| `tcsh` | Enhanced C Shell | `tcsh` |
| `ksh` | Korn Shell | `ksh` |
| `zsh` | Z Shell (modern, macOS default) | `zsh` |

```bash
cat /etc/shells        # list available shells
echo $SHELL            # current login shell
chsh -s /bin/zsh       # change default shell
```

---

## 6.3 Comparison of Shells

| Feature | sh | bash | csh/tcsh | ksh | zsh |
|---|---|---|---|---|---|
| Scripting syntax | Bourne | Bourne-compatible | C-like | Bourne-like | Bourne-like |
| Command history | No | Yes | Yes | Yes | Yes |
| Tab completion | No | Yes | Yes (tcsh) | Limited | Advanced |
| Arrays | No | Yes | Yes | Yes | Yes |
| Aliases | No | Yes | Yes | Yes | Yes |
| Best for | Portability | General use & scripting | Interactive use | Scripting | Customisation |

**Key point:** bash is the most popular and widely used for scripting.

---

## 6.4 Shell Programming in Bash

### Variables
```bash
name="Ravi"             # no spaces around =
age=20
echo "Name: $name, Age: $age"
```

### Input / Output
```bash
read -p "Enter your name: " user
echo "Welcome $user"
```

### Command-line arguments
```bash
echo "Script: $0"
echo "First arg: $1"
echo "All args: $@"
echo "Count: $#"
```
Run: `./script.sh apple banana`

### Arithmetic
```bash
a=10; b=5
echo $((a + b))         # 15
sum=$(expr $a + $b)     # older style
```

### Command substitution
```bash
today=$(date +%F)
echo "Today is $today"
```

### Special variables
| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1..$9` | Arguments |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Exit status of last command (0 = success) |
| `$$` | Process ID of script |

---

## 6.5 Statements

### a. Conditional Statements

**if / elif / else**
```bash
#!/bin/bash
read -p "Enter a number: " n
if [ $n -gt 0 ]; then
    echo "Positive"
elif [ $n -lt 0 ]; then
    echo "Negative"
else
    echo "Zero"
fi
```

**Test operators**

| Numbers | Meaning | Strings / Files | Meaning |
|---|---|---|---|
| `-eq` | equal | `=` / `!=` | equal / not equal |
| `-ne` | not equal | `-z str` | string empty |
| `-gt` | greater than | `-f file` | file exists |
| `-lt` | less than | `-d dir` | directory exists |
| `-ge` | greater or equal | `-r / -w / -x` | readable/writable/executable |
| `-le` | less or equal | `&&` `\|\|` | AND / OR |

**File check example**
```bash
if [ -f /etc/passwd ]; then
    echo "File exists"
fi
```

### b. Looping Statements

**for loop**
```bash
for i in 1 2 3 4 5
do
    echo "Number: $i"
done

for ((i=1; i<=5; i++))      # C-style
do
    echo $i
done

for f in *.txt              # loop over files
do
    echo "File: $f"
done
```

**while loop**
```bash
count=1
while [ $count -le 5 ]
do
    echo "Count: $count"
    ((count++))
done
```

**until loop** (runs until condition becomes true)
```bash
n=1
until [ $n -gt 5 ]
do
    echo $n
    ((n++))
done
```

**Loop control:** `break` (exit loop), `continue` (skip to next iteration)

### c. Case Statements

Used instead of many `if-elif`. Good for menus.
```bash
#!/bin/bash
echo "1. Date  2. Users  3. Disk  4. Exit"
read -p "Choose: " ch
case $ch in
    1) date ;;
    2) who ;;
    3) df -h ;;
    4) echo "Bye"; exit ;;
    *) echo "Invalid choice" ;;
esac
```
- `;;` ends each case, `*` = default, `esac` ends the block.

### Bonus: simple function
```bash
greet() {
    echo "Hello, $1"
}
greet "Sita"
```

---

## 6.6 System Shell & Environment Variables

**Environment variables** = named values that affect how the shell and programs behave.

| Variable | Meaning |
|---|---|
| `HOME` | User's home directory |
| `USER` | Current username |
| `PATH` | Directories searched for commands |
| `SHELL` | Current shell |
| `PWD` | Present working directory |
| `HOSTNAME` | System name |
| `PS1` | Shell prompt format |
| `LANG` | Language/locale |

```bash
echo $HOME              # view one variable
printenv                # list all environment variables
env                     # same, also runs commands in custom env
set                     # shell variables + functions
export MYVAR="hello"    # make variable available to child processes
unset MYVAR             # remove variable
export PATH=$PATH:/opt/myapp/bin    # add to PATH
```

**Make permanent** (add to file, then reload):
```bash
echo 'export PATH=$PATH:/opt/myapp/bin' >> ~/.bashrc
source ~/.bashrc
```

| File | When it runs |
|---|---|
| `/etc/profile` | Login, all users |
| `~/.bash_profile` | Login, one user |
| `~/.bashrc` | Every new interactive shell |
| `~/.bash_logout` | On logout |

**Useful system commands in scripts**
```bash
date            # date & time
whoami          # current user
uptime          # system load
df -h           # disk usage
free -m         # memory usage
ps aux          # running processes
```

---

## Mini Example: System Info Script

```bash
#!/bin/bash
echo "User     : $(whoami)"
echo "Host     : $(hostname)"
echo "Date     : $(date)"
echo "Shell    : $SHELL"
echo "Home     : $HOME"

read -p "Show disk usage? (y/n): " ans
case $ans in
    y|Y) df -h ;;
    n|N) echo "Skipped" ;;
    *)   echo "Invalid" ;;
esac
```

---

## Quick Revision

| Task | Syntax |
|---|---|
| Shebang | `#!/bin/bash` |
| Variable | `x=5`, use `$x` |
| Read input | `read x` |
| If | `if [ cond ]; then ... fi` |
| For | `for i in ...; do ... done` |
| While | `while [ cond ]; do ... done` |
| Case | `case $x in 1) ... ;; esac` |
| Export variable | `export VAR=value` |
| Run script | `chmod +x s.sh && ./s.sh` |
