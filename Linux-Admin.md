<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

*********************************************
*********************************************


# LINUX - ADMIN

#### Author: Sander T. Elzinga


*********************************************
*********************************************
<br>
<br>
<br>
<br>
<br>
<br>

<div style="break-after: page;"></div>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Copyright (c) 2026 Sander Elzinga, <sander.elzinga@gmail.com>.   
The text in this book is issued by Sander Elzinga as an Attribution Share-alike license, code CC-BY-SA 4.0. License Deed: <https://creativecommons.org/licenses/by-sa/4.0>.

<div style="break-after: page;"></div>


*********************************************
# TABLE OF CONTENTS

- [Introduction](#introduction)
- [Bash Revisted](#bash-revisited)
- [Help & Documentation](#help--documentation)
- [System & Service Management](#system--service-management)
- [Process & Performance Monitoring](#process--performance-monitoring)
- [Storage, Disk & File System Management](#storage-disk--file-system-management)
- [File Operations & Text Processing](#file-operations--text-processing)
- [User, Group & Permission Management](#user-group--permission-management)
- [Package & Software Management](#package--software-management)
- [Networking & Connectivity](#networking--connectivity)
- [Security, Hardening & Auditing](#security-hardening--auditing)
- [Logging & Troubleshooting](#logging--troubleshooting)
- [Automation, Containers & Infrastructure as Code](#automation-containers--infrastructure-as-code)
- [Biliography](#bibliography)
- [Appendix](#appendix)

<div style="break-after: page;"></div>


*********************************************
# INTRODUCTION
  
This book focuses on the use of a Bash environment to administer a Linux Setup. Most commands and configurations were tested on a Dell laptop running Ubuntu 24 and a VPS running Ubuntu 26.

This book, [Linux Admin](/.Linux-Admin.md) follows two chapters of the accompanying book [Linux Theory](./Linux-Theory.md). 

- [Bash](./Linux-Theory.md#bash)
- [System Utilities](./Linux-Theory.md#system-utilities)


This book is practical. For example, environment variables of the shell are not explained here (they were discussed in the Linux Theory book), but the management of the PATH environment will be discussed. Being a practical work, this book discusses *commands*. Each command will have a dedicated section in the relevant chapter. 

Disclaimer: I am not a Linux specialist, nor a Linux Kernel developer. I used Linux in a personal context and sometimes professional context for the last 30 years or so. The choices made in terms of breakdown, level of detail etc. are mine and were made in this non-specialist capacity. It turns out that it worked well for myself, and I hope that others can enjoy the same benefit. I actually set out to write a short summary of the key theory behind a working Linux system, to then deep-dive in the administrative aspects (which was more a way for me to learn about Linux and then link it to the practically of it). Over time I dug deeper and deeper and the rabbit hole turned out to go deep. Real deep. 

Both books come under an open source sharealike license, details of which can be found next to the books: <https://github.com/stelzinga/Linux/blob/main/LICENSE.md>
  
Constructive suggestions and comments are welcome and can be sent to <sander.elzinga@gmail.com>. Please reference the chapters and section(s) in your mail.

Sander Elzinga, Hong Kong, December 2026.

*********************************************
# BASH REVISITED
________________________________________

*********************************************
# HELP & DOCUMENTATION
________________________________________
##

*********************************************
# SYSTEM & SERVICE MANAGEMENT
________________________________________
##

*********************************************
# PROCESS & PERFORMANCE MONITORING
________________________________________
##

*********************************************
# STORAGE, DISK & FILE SYSTEM MANAGEMENT
________________________________________
##

*********************************************
# FILE OPERATIONS & TEXT PROCESSING
________________________________________
##

*********************************************
# USER, GROUP & PERMISSION MANAGEMENT
________________________________________
## 

*********************************************
# PACKAGE & SOFTWARE MANAGEMENT
________________________________________
##

*********************************************
# NETWORKING & CONNECTIVITY
________________________________________
##

*********************************************
# SECURITY, HARDENING & AUDITING
________________________________________
##

*********************************************
# LOGGING & TROUBLESHOOTING
________________________________________
##

*********************************************
# AUTOMATION, CONTAINERS & INFRASTRUCTURE AS CODE
________________________________________
##

*********************************************
# BIBLIOGRAPHY
________________________________________
##

*********************************************
# APPENDIX
________________________________________
##


@@@
@@@
@@@
Legacy.

________________________________________
## Man Pages
$ man bash
: gives all arcane details of Bash!

Books are in ~/books/study/ITC:
- Oreilly_Bash Cookbook.pdf
- Oreilly_Bash Pocket Reference.pdf
- Learning the bash Shell - Cameron Newham.epub
- Mendel Cooper_Advanced Bash-Scripting Guide.pdf
- The Linux Command Line, William Shotts a.k.a. TLCL
- Unix and Linux System Administration Handbook 5th Edition, Evi Nemeth, Garth Snyder, Trent R. Hein, Ben Whaley.pdf

The latter is the bible of Linux Administration and has almost everything there is to know about Linux!

Expansion specific:
<https://ostechnix.com/bash-expansion-beginners-guide>

A useful cheatsheet of just the commands. 
<https://devhints.io/bash>


*********************************************
# BASH BASICS
Bash is the default shell in Linux. This section explains bash. basics through the following sub-sections:

- Terminal & Bash
- Moving around
- Syntax 
- Operators 
- Expansion
- Quoting
- Regular Expressions 
- Variables
- Set & Shopt
- && and ||
________________________________________
## Terminal & Bash


### Terminal Title
The terminal window that appears has a title. In GNOME the title changes when doing su or ssh. This is not an issue, but can be confusing. To not update the title is adding the following in .bashrc:
unset PROMPT_COMMAND
export PROMPT_COMMAND=""

### Default Shell
The default shell for a user is set in /etc/passwd
It can be changed by the user using $ chsh
The shell can be changed to any valid shell as per /etc/shells
To permanently change the default shell do one of the following:
$ sudo usermod -s /path/to/shell

$ sudo vi /etc/passwd
: update existing entry with /path/to/shell

### Bash Prompt
Regardless of the Terminal, Bash has 4 prompts: PS1 - PS4.
PS1 -> day-to-day, waiting for command prompt, "$: "
PS2 -> continuation prompt when typing incomplete command, "> "
PS3 -> when select command is used, waiting for input, "#?" 
PS4 -> when doing execution trace (debugging), "+"
________________________________________
## Moving around
Ctrl + a = go to beginning
Ctrl + e = go to end
Ctrl + f = move forward one character
Ctrl + b = move back one character
Alt + b = move back one word
Alt + f = move forward one word
Ctrl + u = delete from start of line to where cursor is
Ctrl + k = delete from end of line to where cursor is
Tab = complete path / command /alias
________________________________________
## Syntax
Bash reads a command line entirely and breaks it down into tokens which are identified using, and separated from each other using 10 meta-characters: space, tab, newline + following characters: | & ; ( ) < >
________________________________________
## Environment 
@@@
.bashrc, .bash_profile /etc vs ~
@@@
________________________________________
## Operators 
Control operators perform a control function. They fan ne newline or any of the following: && || & ;  ;;  ;&   ;;&  |  |&  (  ).

There are various ways to *redirect* data from a string or a file as follows:
- Here String: <<<
- Here document: <<
- Redirect input: <
- Redirect output: >
- Process substitution: <()

Redirectors are discussed in more detail in [## Redirection].
________________________________________
## Expansion 
Expansion is fundamental in Bash. It transforms what you type in the terminal (or script) into a full set of instructions before they are actually run by the OS. It works as follows:
- User types a command incl options + names and hits Enter
- Bash scans everything for expansion patterns
- Bash rewrites the command w each pattern's expanded value
- Fully expanded command is sent to the OS
- User sees command result

There are 9 types of Bash Expansion processed in the following order:
1. Brace Expansion            {}
2. Tilde Expansion             ~
3. Parameter Expansion   ${}   better  "${}"
4. Command Expansion   $()   better  "$()"
5. Arithmetic Expansion   $(())
6. Process Expansion       <()  and >()
7. Filename Expansion     *, ?, [...]
8. Word splitting 
9. Quote Removal

Below is the explanation for each through simple examples, common use cases and common pitfalls. Many examples use the echo command, which could be replaced with printf, but the latter is kept for scripting.

### Brace Expansion
String generation by combining a prefix or suffix with a sequence of members in { }. The output is a space separated list of strings.
NB: Brace Expansion does not work in sh only in bash.

$ echo {a,b,c}.txt   # a.txt b.txt c.txt
$ mkdir -p project/{src,tests,docs,build}
: 4 directories src, test, docs, build in dir project/
$ echo file{1..5}.log
: file1.log file2.log file3.log file4.log file5.log
: The .. syntax is used to generate sequences
$ echo {a..z}           # a b c d e f ... z
$ echo {0..20..5}    # 0 5 10 15 20    i.e., 0 to 20 step 5
$ cp .env{,.bak}     # cp .env .env.bak
: creates empty members, useful to create backups of existing files!

### Tilde Expansion
$ cd ~          # cd into to logged in user's $HOME.
$ cd ~joe    # cd into joe's home directory (whatever it is)

### Parameter Expansion
Standard Bash variable substitution uses $name. By using ${} it is possible to embed string manipulation!

$ name="world"
$ echo ${name}        # world
$ echo ${name^^}    # WORLD (uppercase all) - Bash 4.0+
$ echo ${name^}      # World  (capitalize 1st letter) - Bash 4.0+
$ echo ${#name}     # 5   (length of name)

Strip suffixes or prefixes of a string using # and % within {}.

$ file="report.tar.gz"
$ echo ${file%.gz}     # report.tar   (strip shortest suffix match)
$ echo ${file%%.*}     # report   (strip longest suffix match)
$ echo ${file#*.}        # tar.gz  (strip shortest prefix match)
$ echo ${file##*.}      # gz        (strip longest prefix match)

Defining default values:
$ echo ${name:-"stranger"}
: "stranger" if $name is unset or empty
$ echo ${name:="stranger"}
: as above + assigns "stranger" so name is not empty.

Pitfalls: spaces within braces
$ name="sander"
$ echo ${  name  }     # bash: ${ name }: bad substitution
$ echo ${name}         # sander

### Command Expansion
A.k.a. Command Substitution via $(). In older versions back ticks were used `command` and although it works avoid it! 

$ echo "Today is $(date +%A)"
: Today is Monday
$ echo "Logged in as $(whoami)" 
: logged in as sandman
$ echo "Kernel: $(uname -r)"
: Kernel: 6.17.0-35-generic

Using it to capture the output into a variable:
$ files=$(ls *.txt)
$ echo "Text files found: $files"
: NB: don't use quotes around $(ls *.txt) i.e. dont use "$(ls *.txt)" as this will result in a single long string being assigned to files e.g. given file1.txt and file2.txt:
$ ls -l $(ls *.txt)
: this works and is the same as ls -l *.txt
$ ls -l "$(ls *.txt)"
: ls: cannot access 'file1.txt'$'\n''file2.txt'$'\n': No such file or directory

### Arithmetic Expansion 
Not the greatest feature but for integer math it works:

$ echo $((2 + 2))         # 4
$ echo $((4 / 2))          # 4
$ echo $((10 % 3))      # 1  (modulo / remainder)
$ echo $((2**10))        # 1024  (exponentiation)
$ x=5
$ echo $((x * x))          # 25

Pitfalls: spaces
$ echo $(   ( 2+2 )   )    # syntax error
NB: you can have spaces around the numbers i.e. $((2+2)), $((  2 +  2 )), but no spaces between $ and ( or ).

### Process Expansion
Advanced topic. Lets you treat output of a command as if it were a file.

$ diff <(sort file1.txt) <(sort file2.txt)
: shows difference between sorted files file1.txt and file2.txt.

### Filename Expansion
A.k.a. globbing, uses three special characters: *, ? and [...] and **. It only works on files i.e., it assumes there are files that need to be 'globbed'. ** matches all files and zero or more sub-directories recursively.

$ ls *.log          # all .log files in current directory
$ ls file?.txt     # file1.txt, fileA.txt, etc.
$ ls [aeiou]*    # files starting with a vowel
$ ls **/*.js       # all *.js files, recursively (enable with: shopt -s globstar)

difference with brace expansion:
$ echo file{1,2,3}.txt  # brace expansion - no filesystem check
$ echo file*.txt          # globbing — matches actual files on disk

Pitfalls: Quoting matters!!!!
*.txt unquoted expands to matching filenames on disk. 
"*.txt" quoted passes a literal asterisk to the program. 
This difference is one of the most common sources of bugs in shell scripting — and one of the most confusing for beginners because it fails silently. 

Example:
Assume two files 'file name.txt' and filename.txt then:
$ ls -l *.txt 
: works because ls finds all instances of .txt. even files with spaces which are passed as if they have ' ' quotes around them.
$ find . -name *.txt
: fails, expansion kicks in, so find sees: file name.txt filename.txt  -> 3 words
$ find . -name '*.txt'
:works, bash passes '*.txt' as a literal to find and then find handles the string through its internal regular expression logic i.e., it reads an * to expand within find. 

In a script:
for file in *.txt; do
    cat "$file"
done

Note " " around $file to avoid cat doing 'cat file' &&  'cat name.txt'.

This does not work:
for file in $(ls *.txt); do
    cat "$file"
done

Explanation:
- ls *.txt outputs file name.txt
- $(...) spits that raw text back into the for loop.
- Bash sees spaces in the raw text and splits it into two separate loops.
- Script tries to find a file named file and a file name.txt. You get two "No such file or directory errors". See also below.

### Word Splitting
Word splitting is the step where Bash takes the results of parameter expansion, command substitution, and arithmetic expansion and splits them into separate tokens wherever it finds white space. The characters bash splits on are defined by the special variable $IFS (Internal Field Separator), which defaults to space, tab, and newline.

$ files="one.txt two.txt"
$ ls $files     
: ls works as it sees 2 arguments: one.txt two.txt
$ ls "$files"  
: ls fails as it sees 1 single argument "one.txt two.txt"

This is fundamental in the handling of variables:
- File paths -> *use* quotes
- Command options -> *don't* use quotes
- Command arguments -> depends

e.g., 
$ openssl ${OPTIONS} "${SRC}"  "${DST}"
: openssl sees multiple command options, a single SRC and a single DST even if SRC and/or DST have spaces!

### Quote Removal
After all other expansions have run, Bash strips out any quote characters -single quotes ', double quotes ", and backslashes \ -  that were used to control expansion but are not meant to appear in the final output.

$ echo "hello world"   # quotes removed: hello world 
$ echo 'it'\'s fine'         # backslash removed: it's fine
$ echo "\$HOME"       # backslash escapes $: $HOME

### Order of Expansion
The above order is important and typically leads to pitfalls:

$ n=5
$ echo {1..$n}    # prints {1..$5} 
NB: $n is expanded AFTER brace expansion, hence no expansion of n to 5.
________________________________________
## Quoting
Quoting is perhaps the biggest cause for issues in Bash commands or Bash scripts not working.

Certain commands apply expansion themselves, or they need to apply regex logic (see below). In those cases it is necessary to quote the options behind such commands. This will be made visible below for commands like find, sed, grep.
See also [## Quoting Revisited] in [# BASH PROGRAMMING].

"${HOME}"   # OK  — most explicit, always safe
"$HOME"      # OK  — safe, just as good
$HOME        # NOK  — works for HOME but inconsistent habit
${HOME}     # NOK -- no real difference from $HOME

Braces are important when typing something after variable:
"${HOME}_data"     # OK, expands to /home/sandman_data
"$HOME_data"       # NOK tries to expand HOME_data (doesn't exist)
________________________________________
## Variables
Syntax: variable=value
Value cannot start with a nr, can be upper or lower case. If it is entirely uppercase, convention says it is a system variable. 

Variables take the type assigned to them (but see below):
$ var1="Word"   # note use of " " to indicate string
$ year=2021
$ pi=3.14152

There cannot be spaces before and/or after the '=' e.g.,
$ var1 = "Word"     # fails
$ var1= "Word"      # fails 

Call value assigned to variable using $var or better ${var}.
$ echo ${var1}   # shows Word 

Re-assign values to existing variable:
$ var1=3.14152
$ echo ${var1}      # shows 3.14152
$ echo "${var1}"   # same, but it is better to quote 

### Global and Local variables
By default variables are global (available throughout a session or script). Notably in script functions it is useful to declare local variables: 
local var=azerty

Even if the script also has a var declared var=qwerty, it will *not* be overwritten with the value of the var in the function.

### Variable Types
Bash supports a few types, but not like other programming languages. Bash stores all variables as string. To use floating point arithmetic you need to tinker with awk and bc!

### Variable Assigning from a Command
Syntax ->  var=$(command)
$ var=$(date)      # var gets output of command date

### Variable Removal
Syntax: unset var

### Readonly Variables
$ readonly var="ola"     # creates var which cannot change 
$ declare -r var="ola"   # similar to above 

NB: A readonly var cannot be reassigned a value or unset!

### Builtin Variables
For below just do: $ echo $xx
$? = exit status of last command
$$ = process id for bash session
$0 = script name (or executable)
$1 .. $9 = arguments passed to script (positional parameters)
$# = length of value (or variable) or nr arguments passed
$@, $* = array of the positional parameters

NB: $0 results in either (relative) path to script, or script name.

## Exporting Variables
Makes var available for child processes of current shell.
$ export var=value
$ declare -x var=value  #same as above

To see a list of all variables currently known in a bash session type: export. The command printenv gives similar to above (exported variables) plus some more. Alternatively use setenv.
________________________________________
## Set & Shopt
The set built-in changes shell options, controls script behaviour and manipulates positions parameters. Shopt (shell options) changes the behaviour of the shell when using command line. In most cases avoid shopt. 

Below a list of the most common scripting options used in scripts.
set -e -> errexit, exit script if any error
set -u -> nounset, treats unset or undefined variables as error
set -o pipefail -> in a pipe, return exit status of last command to fail (rather than the exit status of last command)  
set -euo pipefail -> combination of above three
set -x  -> xtrace, prints every command and its expanded arguments (for debugging) 

________________________________________
## && and ||
In Bash, && and || are logical operators used to chain commands together based on whether the previous command succeeded or failed. They rely on a command's exit status, where 0 means success and any non-zero number (1–255) means an error occurred.

###  && Operator (Logical AND)
The && operator runs the second command only if the first command succeeds (returns an exit status of 0).
It is used when second command depends on first one working properly e.g.
$ mkdir dirname && cd dirname
: create dirname and if creation succeeds, move into that directory. If mkdir fails (for example, due to a permission error), cd will not run.

### || Operator (Logical OR)
The || operator runs the second command only if the first command fails (returns a non-zero exit status).
It is used to provide a fallback action or an error message when a command breaks e.g.,
$ cd dirname || echo "Directory does not exist"
: try to enter dirname. If it succeeds, the echo command is skipped. If it fails, prints
 the error message.

### Combining && and ||
It is possible to chain both operators together to create a simple inline if-else statement e.g.,
$ ping -c 1 google.com && echo "Online" || echo "Offline"
: If the ping succeeds, print "Online". If the ping fails, skip the && part and execute the || part to print "Offline".
- Caveat: Be careful when chaining like this. If the command after && fails, the || command will also trigger. For complex logic, standard if / else blocks are safer.


*********************************************
# SYSTEM ADMINISTRATION BASICS
  
System Administration lists commands to manage a Linux system. It is broken down in key topics sysadmins perform. For each topic the objective is explained first and then the command(s) that achieve the objective as well as common pitfalls. Where relevant broader concepts are explained e.g., configuration files. If commands require installation, it is indicated with the command to install it.
The reader is expected to know how to use: man command, help command (for shell built-ins) , command --help.

Each command is discussed in a section level 3 e.g., ### ls


*********************************************
# DIRECTORIES AND FILES

________________________________________
## Info on Files

### ls
$ ls        #list files in CWD
$ ls -d    #list directories in CWD
$ ls -l     #list files in CWD in long form
$ ls -al   #list files in CWD incl hidden files in long form
$ls -ils    #list files in CWD w i-node, size in long form
$ls -ilsS   #list long form list w i-node, size sorted by size
$ls -ilshS  #list long form w i-node, sort human readable size
$ ls -l name*  #list long form starting with "name" in CWD

### stat
$ stat filename  #show details (type, timestamp, ...)
$ stat dirname   #same, stat does not differentiate 

## lstat
$ lstat   #similar, but for soft links show detail of link not file

### file
$ file filename  #show datatype (UTF, ASCII, binary, mp3, ...)

### realpath
Prints full path to, and including the target. Assume being in /home/user/dir1/dir2/ and dir2 contains file.txt

$ realpath file.txt
: result: /home/user/dir1/dir2/file.txt

### dirname
Prints name of the directory holding a file or directory. Assume being in dir2 in above path to file.txt, then:

$ dirname file.txt
: result: . i.e., the current directory, little value in thisbise

To get the full path to the file, but not including file.txt itself:

$ dirname "$(realpath file.txt)"
: result: /home/user/dir1/dir2

### du
Disk Usage for files although mostly used for content of directories.
$ du filename      #size details of filename
$ du -h filename  #size details of filename, human readable
$ du -h directory  #size details recursively, human readable
$ du *              #size details each file,  sub-directory in CWD
$ du -s *          #size summary each file, sub-directory in CWD  
$ du -d 1 -h     #size human readable but recurse only 1 level
$ du . -k -d 1 | sort -rn    #size in kB, recurse 1 level, sort by size 
$ du . -k -d 1 | sort -k 1 -rn  #same
$ du . -k -d 1 | sort -k 2        #size each file/dir sorted by name
$ du -smc .[!.]* * | sort -g  #size file/dir, non recursive sorted by size in general numerical sort
________________________________________
## Info on Commands

### which
$ which command    #show where command is, unless it is a builtin
: uses PATH to search for all locations

### help
$ help                #show builtin commands

### compgen
$ compgen -b     #show builtin commands, clean list

### realpath
$ realpath command   #show full path to command, resolving symbolic links 

________________________________________
## File Manipulation

### touch
$ touch filename
: change timestamps for access, modify, change (not birth) 
: if filename does not exist create it

### mkdir
$ mkdir dirname     #create directory dirname
$ mkdir -p /path/path/dirname
: create directory dirname + parent dirs to it if not existing

### rm
$ rm filename       #!!! delete filename
$ rm -r dirname    #!!! deletes recursively dirname
$ rm -ri dirname   #delete dirname + contents, ask confirmation  
$ rm -rf dirname   #!!! delete dirname + contents, ask no confirmation  
: useful if there is an alias rm='rm -i'. Without the -f rm would ask confirmation for each file and dir!

### rmdir
$ rmdir dirname   #!!! delete dirname, only If dirname is empty

### cp
$ cp filename file.bak  #copy filename to file file.bak
$ cp filename dirname  #copy filename into directory dirname
$ cp -r dirname dirname.bak   #copy directory dirname recursively to new directory dirname.bak
: NB: if dirname.bak exists, then copies *into* dirname.bak

### ln
$ ln -s subdir slink   #create symlink slink that points to subdir

________________________________________
## Zipping and Compressing Files

### tar
Tar is the command to create a zipped file without compression. The zipped file is called "tarball"

$ tar -cf file.tar dir file   #create tarball file.tar from dir + file
$ tar -tvf file.tar              #show content of file.tar verbosely
$ tar -xf file.tar               #extract content file.tar into CWD
$ tar -xf file.tar -C dir     #extract content tarball file.tar into dir
$ tar -uf file.tar afile      #update afile in file.tar if afile is newer
: if afile does not exist in file.tar then add it

Tarballing + Compressing Files
It is possible to compress tarballs whilst creating the tarbal (zip behaviour).

$ tar -czf file.tar.gz dir  #create file.tar.gz of dir (force name name .gz)
$ tar -xzf file.tar.gz      #unzip + extract all files from file.tar.gz 
$ tar -ztvf file.tar.gz     #show content of file.tar.gz verbosely

### gzip
$ gzip file.tar   #zip file.tar to file.tar.gz (adds .gz) + delete file.tar
$ gunzip file.tar.gz    #unzip file.tar.gz to file.tar + delete file.tar.gz
$ gzip -d file.tar.gz     #same as above

### zip
$ zip file.gz dir      #tars and zips dir one shot

________________________________________
## Synching Files

### rsync
rsync is an essential tool to synchronise files between a source and destination on the same or across different storages.
The default for rsync is to synch a file if size and modify time differ between src and dst. 
NB: if you had files synched to a FAT drive in a TimeZone Hong Kong and you then change to TimeZone Amsterdam, all files will be synched again because FAT does not work with UTC timstamps like Linux! In countries that have daylight savings all files will be resynched as well. Ergo, do not change timezones. In summary, it is better to use an ext4 drive!

$ rsync srcdir dstdir     #sync srcdir into dstdir
: if srcdir has a file file1 then: dstdir/srcdir/file1
$ rsync srcdir/ dstdir   #sync *content* srcdir into dstdir
: if srcdir has a file file1 then: dstdir/file1
$ rsync -a srcdir/ dstdir   #bundle -rlptgoD options in other words recurse, preserve symlinks/permissions/mod time/ groups/owners
: NB: if a file is deleted in srcdir then it is still in dstdir!
: NB: above options only work if dstdir filesystem supports them
$ rsync -av srcdir/ dstdir       #same but verbose
$ rsync -avh srcdir/ dstdir     #same and human readable
$ rsync -avhP srcdir/ dstdir   #same but show transfer progress (--progress) and keep partial files (-- partial)
$ rsync -avhP --delete srcdir/ dstdir  #same but files deleted in dstdir are deleted in dstdir
$ rsync -avhP --delete --backup --backup-dir=/archive/ srcdir/ dstdir
: as above, but deleted files in srcdir are backed up in /archive
: this works if files are modified or deleted in srcdir
$ rsync -abvhP --delete --backup-dir=/archive/ srcdir/ dstdir
: as above but replace --backup with -b
$ rsync -abvhP --delete --backup-dir=/archive/$(date +%Y-%m-%d) srcdir/ dstdir
: same as above, but backup kept in /archive/yyyymmdd
: rsync creates the yyyy-mm-dd directory
$ rsync -abvhP --delete --suffix=.$(date +%Y-%m-%d_%H:%M:%S) srcdir/ dstdir
: same as above, backup kept in dstdir w appended date
$ rsync -avzhP --delete srcdir/ user@123.12.12.23:~/dstdir/
: ssh sync content local srcdir into dstdir on remote machine
: -z option compresses data in transit
$ rsync -avzhP --delete user@123.12.12.23:~/srcdir/ dstdir/  
: ssh sync content on remote machine srcdir into local dstdir
: -z option compresses data in transit
$ rsync -rlvt --modify-window=1 --delete --progress --omit-dir-times --no-perms --no-owner --no-group srcdir/ tgtdir
: additional options are required for drives (like FAT32, exFAT) that do not support permissions, owners, groups and which have a slight mismatch in modify times (so set margin of 1 sec).

________________________________________
## Downloading Files

### curl
Client URL (curl) is a versatile command to transfer data to or from a server across various protocols (HTTP, FTP, SCP, etc.). It is used for REST API testing, downloading/uploading files, and network debugging.

$ curl https://example.com  #GET (default) HTML page behind a URL
$ curl -L https://example.com  #GET HTML but follow redirects (for when web page moved)
$ curl -O https://example.com/file.zip  #GET file behind URL
$ curl -o /path/myfile.zip https://example.com/file.zip
: download file behind a URL + save to custom path + file name
$ curl -fsSL https://example.com/script.sh | bash
: GET a remote shell script + pipe through bash locally
NB: Using raw curl pipes is risky (the download gets cut off or encounters a web server error). The flags used are critical for safety: 
-f (--fail): prevents bash from executing anything if server returns an HTTP error (like a 404 Not Found or 500 Internal Server Error). Without this, your shell might accidentally execute the HTML of the error page.
-s (--silent): mutes the progress meter so it does not clutter your terminal output.
-S (--show-error): works w -s to ensure that if request actually fails, the error message is still printed.
-L (--location): follow HTTP redirects if script has moved to a different URL

### wget
World Wide Web get (wget) is optimized for bulk downloading and can recursively download entire websites. It is essentially a good crawling tool. 
$ wget https://example.com
: connect to the main page (index.html) and download it
$ wget -m https://example.com
: same as --mirror remote website locally
$ wget -m -p--convert-links https://example.com
: -p = --page-requisites download css files even if stored elsewhere
: --convert-links modifies links to local files, not path from which it was copied

________________________________________
## Finding Files - and Doing Things to Them
The find command searches a directory recursively (default) and can be specific about what file to find *and* what to do with it once found. Format: find directory options. 
When file is mentioned below it can also include sub-directories. Note the use of '...' to avoid shell expansion! 

### find (basic)
$ find . -name trial.txt   #find files trial.txt recursively in CWD
$ find /path/name  -name trial.txt   #find files trial.txt in /path/name
$ find . -name trial*    #error, unlike ls, does not work, use:
$ find . -name 'trial*'   #find files starting w trial in CWD
$ find . -name trial\*   #same, escape * to not expand
$find . name '*'            #find all files recursively in CWD
$ find . -maxdepth 1 -name 'trial*'   #same, stay in 1st level of directory
$ find . -maxdepth 2 -name 'trial*'   #same, stay in 2nd level of sub-directories
$ find . -type f     #fifind files of type file in CWD 
$ find . -type d    #find files of type directory in CWD  
$ find . -type l      #find files of type symlink in CWD 
$ find . -type f -size +1k   #find files of size >1kbyte in CWD 
$ find . -type f -size +1M  #find files of size >1Mbyte in CWD 
$ find . -name '*' -size +1k -size -8M   #find files between 1k and 8Mbyte in CWD 

### find (with find defined actions)
$ find . -name '*.txt' -print   #same as find . -name '*.txt' -> -print is default action
$ find . -name '*' -ls   #same as ls -dils
$ find . -name '*.txt' -delete   #!!! delete matching filename(s) 
$ find . -regex '.*[^-_./0-9a-zA-Z].*'  #find a regex NB: note ' and '
: search any path containing characters not in [-_./0-9a-zA-Z]
: a path "/some /what" would be flaged as it contains a space

### find (with user Defined Actions via exec)
$ find . -name '*.txt' -exec ls -l '{}' ';'   #execute ls -l on output of find reflected by {}
: the command needs to be closed by ; 
: to avoid Bash Expansion the {} and ; are quoted
$ find . -name '*.txt' -exec ls -l '{}'  \;   #same, but ; is escaped i/o quoted

### find (with user Defined Actions via xargs)
See also redirection for "|". xargs is very powerful!
$ find . name '*.txt' -print | xargs ls -l  
:same as exec above BUT, it will fail if find output has spaces
$ find . name '*.txt' -print0 | xargs -0 ls -l
: same above but will not fail if find output has spaces
$ find . name '*.txt' -print0 | xargs --null ls -l
: same as above but use --null as argument i/o -0
$ find . -name '*.mp3' -print0 | xargs -0 file |grep '320 kbps'
: find all 320 kbps quality mp3 files by piping each found file through 'file' to get file-type details and then grepping on 320 kbps (see also grep below).


*********************************************
# FILE CONTENT
If a file is text based, its content can be viewed, appended to and altered. 

________________________________________
## File Content Display 
Below commands are often used after a pipe '|', see [# REDIRECTION]. None of these commands change content! Instead of filename, it is possible to use stdin i.e., just type something, terminated with Ctrl+D.

### cat
$ cat filename   #show content filename regardless of type
: shows garbage for binaries, compressed files, etc.

### tac
$ tac filename   #like cat but reverses content (top=bottom, bottom=top)

### more
$ more filename
: shows first page of content <space> moves forward 1 page
: NB: use less instead!

### less
$ less filename
: same as above, but much richer functionally!

________________________________________
## Sorting Content
Below commands do not change content.

### sort
$ sort filename
: sort filename alphabetically, numbers come before letters
$ sort -n filename
: sort filename numerically, numbers come after letters
$ sort -r filename
: random sort filename
: NB: sort is more useful when used in redirection (see below)

### cut
$ cut -d ':' -f 1 filename
: divvy up filename based on delimiter : and show field 1

### uniq
$ uniq filename
: show only unique lines in filename
$ uniq -c filename
: show unique lines but pre-fix with count of each entry 
$ uniq -d filename
: show only duplicate lines  

### head
$ head -n 5 filename   #show first  5 lines of filename
$ head -5 filename       #same as above

### wc
$ wc file      #show nr characters, words and lines in file
$ wc -l file   #show nr lines in filename 

### diff
$ diff file1 file2
: shows differences between file1 and file2
: the format is hard to read though

$ diff -c file1 file2
@@@
@@@ need to study diff more
@@@
________________________________________
## File Content Manipulation 
Manipulating file content relies on [## Regular Expressions].

### sed
sed (stream editor) is a powerful search/replace command. It is often used in a redirection, see [# REDIRECTION]. By default sed uses BRE regex, but it can be overridden with -E to use ERE. Below commands also work in vi. There are many more options, but below will be sufficient in most cases. Unlike grep, sed can change text in a file with the -i option (in place). Unlike grep, sed prints all lines, including the changed ones unless the -n option (silent) is used. It is better to always single quote the pattern to sed for.
Details: <https://www.gnu.org/software/sed/manual/sed.html>

Basics
$ sed -n '1p' filename           #print first line from filename
$ sed -n '/old/p' filename    #print lines containing old 
: same as grep, but longer to type -> grep is preferred
$ cat filename | sed -n '/old/p'     #same as above
$ cat filename | sed -n '/old/!p'    #print lines that do not match old (like grep -v)
$ cat filename | sed 's/old/new/'    #substitute old w new
$ cat filename | sed 's_old_new_'    #same, sed supports different internal separators, convention is /
$ cat filename | sed 's/.ow/new/'
: for every line in filename w row, sow, bow,... substitute w new
$ cat filename | sed 's/o\?ld/new/'
: for every line in filename w either ld or old, substitute w new
: NB ? is escaped, required in BRE
$ cat filename | sed -E 's/o?ld/new/'
: same as above, no escape needed because -E makes sed follow ERE
$ cat filename | sed 's/o*ld/new/'
: for every line in filename w ld, old, oold, etc substitute w new
: NB: * is not escaped, no need in BRE
$ cat filename | sed 's/\(r\|b\)ow/new/'
: for every line in filename w row or bow substitute w new
$ cat filename | sed -E 's/(r|b)ow/new/'
: for every line in filename w row or bow substitute w new
$ echo "first, last" | sed -E 's/(.*),(.*)/\2,\1/'
: swap first w last, using groups () + reference to them \2 , \1

In place changes 
These changes are done directly in a file.
$ sed -i 's/old/new/g' filename
: replace in-place all occurrences of old with new in filename
$ sed -i 's/old/d' filename
: !!! delete lines containing old (test w sed 's/old/d' filename)

### grep
Global regular expression print. A read only tool to find and filter strings. Unlike sed, grep by default prints only lines that match a pattern. 
NB: grep cannot mimic sed, whereas sed can mimic grep.
It is better to always single quote the pattern to grep for. 

$ grep 'old' filename
: find all lines in filename that have old
$ grep -v 'old' filename
: find all lines in filename that do not have old
$ grep -i 'old' filename
: find case insensitive string i.e., oLd, OLD, ... in filename
$ grep -l 'old' *
: find files that contain old
$ grep -L 'old' *
: find files that do not contain old
$ grep '^old' filename
: find lines in filename that start with old
$ grep 'old$' filename
: find lines in filename that end with old 
$ grep '^old\|new$' filename
: find lines in filename that start with old OR end with new 
$ grep -E 'word1|word2' filename
: find an line w word1 OR word 2. NB: -E = use ERE.
$ grep -e 'word1' -e 'word2' filename
: same as above
$ grep -E 'word1.*word2|word2.*word1' filename
: find any line w word1 AND word 2. NB: -E = use ERE.
$ grep -word1 filename | grep word2
: same as above

### awk
@@@ need to find more details on this, it is very complete
@@@
@@@
________________________________________
## File Content Spelling Check

### aspell
aspell spell checks text files. It is an interactive program that changes file content:
$ aspell check filename
: open dialogue and highlight possible wrongly spelled words and propose actions 1), 2) I, R, x etc. If one selects say 2, highlighted word is replaced with proposal under 2 and next word is highlighted. Other options include I (capital i) to ignore any occurrence of highlighted word going forward, R to replace all occurrences, and x to exit. 

________________________________________
## File Editing 
To edit files directly use any of the following: vim, vi, nano or emacs. Preferred is vim = "vi improved". Most Linux distros ship with it. Nano is sometimes needed when vim is not yet installed or 8s. Ot the default e.g., visudo. 

### vim
Vi improved has syntax higlighting, more commands, embedded scripting, additional configuration in addition to the  standard vi functionality. Below is a list of essential and smart commands for vim, knowing that all vi commands also work in vim. 
- moving around -> use Cursor, PgUp, PgDn
- deleting -> use Backspace>/Del
Rest mostly same as vi! 

### vi
Below a list of essential commands. Letters used in commands are case sensitive.
vi has three modes: 
    Normal Mode a.k.a. Command mode -> Esc
    Insert mode -> i, R, a, A, o, O
    Command-Line mode -> Esc :
Edit a file with vi: $ vi filename
: creates hidden file .filename.swp in which changes are made

Command mode:
Switch to command mode -> Esc
Moving around one character/line -> use keys h/j/k/l
Moving pages up/down -> Ctrl f, Cfrl b
Move begin/end line -> 0/$
Move back/forward to start of word -> b/w
Move to top/bottom page -> gg/G
Delete character under cursor like hitting Del -> Esc x
Delete character before cursor like Backspace -> Esc X
Delete word from cursor until end incl last space -> Esc dw
Delete all content of file -> Esc :1,$d
Undo an update -> Esc u
Reverse an undo -> Ctrl r
Copy (yank) a line -> Esc yy
Copy (yank) inner word (no spaces) under cursor -> Esc yiw
Copy (yank) word (incl trailing space) -> Esc yaw
Copy (yank) 3x word (incl trailing space) -> Esc 3yw
Paste copied words after cursor -> Esc p
Paste copied words before cursor -> Esc P   # capital p
Paste a line below current cursor -> Esc p
Change word from cursor + stay in insert mode -> Esc cw 
Change word under cursor + stay in insert mode-> Esc ciw
Find wOrD -> Esc /wOrD
Go to next occurrence of wOrD -> n
Select text w cursor -> Esc v  
# then use cursor to select text and yank it or delete it (d)
# then paste it somewhere using above Paste commands
Join line below to current line -> Esc j

Insert mode
Switch to insert from cursor -> i                       # lower case i
Switch to insert mode from start of line -> I  # upper case i
Switch to replace from cursor -> R
Switch to append after cursor -> a 
Switch to insert mode from end of line -> A   

Command Line Mode
Switch to command mode -> Esc :
Save file -> Esc :w
: this flushes data from .filename.swap to filename
Quit -> Esc :q
Quit w/o save -> Esc :q!    # force if changes were made
: this also deletes the .filename.swp hidden file
Save file and quit -> Esc :wq
: this also deletes the .filename.swp hidden file
Cancel search -> Esc :noh
Search replace, NB: vi uses sed regex logic e.g.,
Search/replace in current line -> Esc :s/search/replace
Search/replace in entire file -> Esc :1,$ s/search/replace/g
Delete all lines in file -> Esc :1,$d

### nano
Nano works like a normal text editor i.e., Cursor, Del, Backspace all work. Saving and quiting are different. Below a list of essential commands. Moving around, inserting and deleting work like in standard text editors.  
Edit a file with nano: nano filename
Save a file: Ctrl o <enter>   "o for "write out"
Exit a file: Ctrl x <enter>

### emacs
Not used.


*********************************************
# TIME AND DATE
Time in Linux uses UTC with an offset for the location of the hardware (normally configured during install). The Network Time Protocol (NTP), assures computer time is accurate at all times. NTP has been replaced in favor of Chrony or systemd-timesyncd. 

________________________________________
## Time & Date Info

$ date
: show Day Of Week, date, time, incl timezone indicator TZI 
: DOW Mmm dd hh:mm:ss AM/PM TZI
$ date -I      NB: capital i not lower case L
: shows only date in yyyy-mm-dd format
$ date -Ins   NB: capital i not lower case L
: show: yyyy-mm-ddThh:mm:ss,123456789+hh:mm
: the last hh:mm is the TZ offset vs UTC
$ date -u
: show UTC date and time
$ date "+%Y-%m-%d %H:%M:%S"
: show full date in yyyy-mm-dd hh:mm:ss format
$ date +%T
: show time in hh:mm:ss format
$ date +%Y
: show full year yyyy nr, 2023, 2024 etc
$ date +%m
: show month mm of year,  01-12
$ date +%d
: show day dd of month, 01-31
$ date +"%Y-%m-%d %H:%M:%S,%3N"
: show date/time in yyyy-mm-dd hh:mm:ss,msec format

### watch
$ watch -t -n 1 "date +%T"
: show time real-time, update every sec, <CTRL>+C to stop

### timedatectl
$ timedatectl
: show all time related system settings incl if NTP is active

### uptime
$ uptime
: show how long system up since last boot
 
### time
$ time command
: by default bash uses builtin time, see below for alternative 
: show how long a command took to run in real/user/sys
: real = total time, user = user time, sys = system time
$ /usr/bin/time -v command
: gives far more details than the shell built-in

### locale
$ locale -a
: shows language and units info
________________________________________
### Time & Date Manipulation 
If NTP is running (check with timedatectl) then changing time is pointless: it will be overwritten by NTP. Assume NTP is always working. It is possible to set the timezone:

$ timedatectl list-timezones
: shows the list of all timezones (use grep for country or city)
$ sudo timedatectl set-timezone Europe/Amsterdam

### Locale Manipulation 
Should not be necessary.


*********************************************
# REDIRECTION

________________________________________
### Redirection to/from file
Pass output of a command in/from file (write into file, read from file).

### >
$ date > filename
: write output of command date in filename
: if filename exists overwrite content
: NB: overwrite *fails* if noclobber 'do not overwrite' is set: 
: Enable protection: set -o noclobber 
: Disable protection: set +o noclobber
: Force overwrite:  >| instead of > for individual commands.
$ png 2>/dev/null
: write error for non-existing command to bit bucket
: the net result is that error message goes silent
$ png > errorfile
: write result of command png to errorfile, but still shows error

### >>
$ date >> filename
: append output of command date in filename

### <
$ sort < filename
: take contents of filename and sort them 
$ sort < filename > newfile
: sort contents of filename and write result into newfile 

### 2>&1
$ command > filename.txt 2>&1
: write result of command to filename.txt and send any error to same file
$ command &> filename.txt
: same as above, but shorter version (modern Bash)

________________________________________
## redirection to/from command
Pass output of a command as input to another command using a 'pipe' or |.

### | (pipe)
$ cat filename | wc -l    #show nr of lines in filename
$ cat filename | sort     #similar as above $ sort < filename

### tee
$ cat filename | tee newfile
: show content of filename + write into newfile (overwrite)
: error messages are NOT sent to file by default (see below)
$ cat filename | tee -a newfile
: show content of filename + append to newfile
$ png |& tee -a newfile
: show output of png (an error msg) + append to newfile
: NB if png would show something in stdout and then throw an error, than both stdout text and stderr text go to newfile


*********************************************
# GROUPED COMMANDS

$ command1; command2  
: execute command 1 and when finished command 2
$ command1; command2 > file
: similar as above, but command 2 is redirected in file
$ { command1; command2; }
: same as first. NB: note the space  after { and before } and ; at the end!
$ { command1; command2; } > file.txt
: same as above, but the result of the group is redirected in file
: this logic is used in scripts!


*********************************************
# SECURITY 


@@@ disabling an account
@@@ end of using to Linux
________________________________________
## User Info
The following commands provide details in relation to User Info. 

### id
$ id               #show real and effective user ids

### whoami
$ whoami   #show current logged in user, same as $ id -un

### who
$ who         #show users logged in on a machine

### w
$ w         #same as who, but more details
________________________________________
## Super User Access
Often one requires root access which can temporarily be obtained with sudo.
Substitute User Do (sudo) allows an unauthorised user to execute a command with elevated privileges (mostly as root). 

Sudo Logic
- The command sudo has a SUID e.g.,
    -rwsr-xr-x 1 root root 277936 Mar  2 20:56 /usr/bin/sudo
- When userX runs sudo it gets UID=0 (=root) access
- When invoked sudo checks whether userX is who he claims:
   userX needs to enter *his* password, not root password
- Once validated sudo reads:
    - /etc/sshd_config +    #if connecting with ssh
    - /etc/sudoers +
    - any additional files in /etc/sudoers.d
- NB: sshd_config manages *how* users are allowed to connect remotely (via ssh), while sudoers manages *which commands* connected users are allowed to run.
- a configured user/group in sudoers gets the associated rights
- a timeout (min) is configured in /etc/sudoers as follows:
    Defaults        timestamp_timeout=1
- During timeout sudo invocations by userX go without password.
- Everything done via sudo is audited and logged (see Troubleshooting).

Sudo Access Rights
The access rights in sudoers are of the following form:
User_Alias Host = (Runas_User : Runas_Group) Tag: Commands
in which:
User_Alias: user or group e.g., root, anuser %sudo, %wheel, %random group
NB: groups are prefixed with %
Host: machine name (use ALL for all Machines)
Runas_User: user command can be run as (most often root)
Runas_Group: group the command can be run as
Tag: optional modifiers e.g., NOPASSWD (removes password prompt)
Command: the command that can be run
NB: in general one wants sudo group to get full access:
%sudo   ALL=(ALL:ALL) ALL

Setting up sudo for userX
As root:
$  usermod -aG sudo userX
: appends sudo group to list of groups for userX 
: NB: above is for Ubuntu, Debian, Mint. 
: On Fedora, Centos and Arch the group is: wheel 
: userX has to log out + log in for changes to take effect
$ sudo visudo
: allows editing sudoers file
: depending on settings this uses nano or vim
: to always use vim, export vim as EDITOR in .bashrc
: or update sudoers file itself with:
    Defaults editor=/usr/bin/vim
: !!! always use visudo, do not vi /etc/sudoers

Changing User Authority 

### su
$ su     #switch  to root (password of root required)
NB: logged in user (who, w) is still the original user
$ su -    #same as above + loads root's environment
$ su userY   # switch to userY (password of userY required)

### sudo
$ sudo command     #run command as root (password logged-in user required)
$ sudo passwd root  #set password root (password logged-in user required)
: then set password for root (type passwd 2x)
________________________________________
## User Manipulation
Often special privileges are required to do below commands.

### usermod
User modification i.e., change details in relation to a user.

$ sudo usermod -aG groupname username
: !!! append username to Group groupname

$ sudo usermod -L username
: lock username's account

$ sudo usermod -U username 
: unlock username's account
________________________________________
## File Owner Manipulation

### chown 
Change ownership if a file or directory.

$ sudo chown newowner filename
: change filename's owner to newowner
$ sudo chgrp newgrp filename
: change the filename's group to newgrp

________________________________________
## File Permission Manipulation
Assume a file with following Permissions for each example.
- r - - r - - r - -

## chmod
Numeric mode
read = 4, write = 2, execute = 1, none = 0
$ chmod 755 filename     #change to: - r w x r w x r - -
$ chmod 755 filename     #change to: - r w x r w x r - x
$ chmod 644 filename     #change to: - r w - r - - r - -
$ chmod -R 644 dirname  #change dir + sub-dir and file in it to: - r w - r - w r - -

Symbolic mode
u (user), g (group), o (others), + (add), - (remove), = (set exaclty)
The set exactly can add/ delete at the same time.
$ chmod u+x filename
: changes to: - r - x r - - r - -
$ chmod g-r filename
: changes to: - r - - r - - r - -
$ chmod 0=x filename
: changes to: - r - - r - - - - x
$ chmod u=rw, go=x filename
: changes to: - r w - - x - - - x
 

*********************************************
# PROCESSES
This section discusses how to use process related commands and relies heavily on on how the Kernel manages processes, see [MGT: 12.3.Assets-EDI-Linux].

________________________________________
## Theory
A process represents a running command or program and is an abstraction through which *system resources* are managed. Essential system resources from the Kernel's perspective are composed of:
- CPU 
- MEM (RAM, SWP)
- I/O -> Network read/write, Disk in/out, keyboard stroke, etc.


1. Why top and vmstat Highlight Disk I/O
They focus on Block Devices. These commands are designed to report performance metrics regarding block storage devices (hard drives, SSDs, and storage arrays) rather than character devices (like a keyboard). The bi and bo columns in vmstat literally mean "Block In" (reads from disk to RAM) and "Block Out" (writes from RAM to disk).
  
2. The Nature of I/O Waits
When a process requests a file from a disk or network, the data transfer is relatively slow. The kernel puts the requesting process into an "uninterruptible sleep" (often marked as state D) until the operation finishes. The wa (I/O Wait) metric in vmstat measures the percentage of time the CPU was idle because it was blocked waiting specifically for local disk operations to complete.
  
3. Paging and Swapping
When a system runs out of physical RAM, the kernel's memory manager moves inactive memory blocks to a dedicated disk partition (swap space), if it exists (!). This paging process results in heavy disk writes, which heavily skew the bo and wa (iowait) metrics.

Tracking Non-Disk I/O
Because top and vmstat focus on block storage and swap activity, they will not show you network traffic (e.g., downloading files) or terminal inputs natively in their standard I/O metrics. If you are trying to track down a performance bottleneck, there are other commands.

- iotop: view per-process disk I/O.
- iostat: view system-wide I/O 

NB: In many Linux tools, I/O is really focussed on drive I/O including NFS drives. Network responsiveness is captured differently.




________________________________________
## Process Display

### ps
The ps command shows snapshot process details and it supports both BSD (no '-' in options) and UNIX options and format. The options determine what to filter on and the format determines how to show it. Confusingly, the options and format are called 'options'. In below commands, output in [...] are not commands but kernel threads. Focus is on BSD options (most used).

$ ps      #show basic information of current user and terminal processes
$ ps a   #show all processes run from a terminal
$ ps ax  #show all processes currently running
$ ps aux  #show all processes currently running, user oriented format
: details: user, pid, cpu, mem, vsz, rss, tty, start, time, command but not niceness
$ ps  aux --forest   #same, but shows parent/child relation
$ ps axl --forest     #same, but output focuses on PPID, PID,  niceness
$ pstree    #shows hierarchy of processes, but lacks details

### top
The most versatile command for monitoring processes real-time. It can be invoked with options, but these can also be achieved from within top. By default, top opens up as a window consuming the entire terminal size, divided in two sections:
- Summary Area (top)
- Task Area (below)

It is possible to split the window into 4 separate windows using the 'A' key, in which each have their own configuration (columns, sort order) but it is not discussed here. 

Summary Area
- Uptime & Load Averages over 1, 5 and 15 min, 1 row
- Task & CPU states: 1 row Task overview, 1 or more rows %CPU since last refresh
    - us (un-niced user time)
    - sy (sys time)
    - ni (niced user time)
    - id (idle time, includes network I/O)
    - wa (wait time for I/O completion, disk I/O only)
    - hi (time spent servicing HW interrupts)
    - si (time spent servicing SW interrupts)
    - st (time stolen from the vm by the hypervisor) 
- Memory usage (in KiB, MiB, GiB, TiB) in 2x rows:
    - 1: physical memory: 
        - total (MemTotal)
        - free (MemFree)
        - used (MemTotal -MemAvailable)
        - buff/cache (Buffers + Cached  + SReclaimable)
    - 2: swap memory: 
        - total (SwapTotal)
        - free (SwapFree)
        - used (SwapTotal -SwapFree)
        - avail (MemAvailable, estimate physical mem available)

Task Area
The task area displays threads *or* processes (toggle with H key). Hence the use of the generic 'task'. The Task Area has the following columns by default, but different columns can be chosen and ordered with the 'f' key: 
- PID: process id
- USER: effective UID
- PR: kernel defined prio (from 0 to 139)
- NI: user defined prio from -20 (highest) to 19 (lowest prio)
- VIRT: virtual mem (=ram, swap, mapped files)
- RES: resident mem (= ram)
- SHR: shared memory (= can be shared w other processes)
- S: state (R, S, D, Z, T)
- %CPU: share of CPU used by processes since last refresh  
- %MEM: share of process' mem/total physical mem
- TIME+: total CPU time used by processes since its start
- COMMAND: command that started the process

top is interactive with an enormous amount of options. Below follow options deemed relevant (all options case sensitive):
f -> field management, to change Task Area columns:
    <cursor> up/down -> move around
    <space> --> select / deselect  for display
    <cursor> left/right -> select/unselect 
      + <cursor> up/down to change order
    s -> sort on the selected column 
    q -> quit
    <esc> -> quit

Global Commands
<space>, <enter> -> refresh now
? or h -> help page, typing it again opens help for windows
    NB: also shows refresh rate, cumulative mode, secure mode 
d or s -> change refresh rate in sec
E -> toggle memory size Summary Area (KiB, MiB, ...)
e -> toggle memory size Task Area (KiB, MiB, ...)
H -> toggle process/thread view 
k -> kill process, PID <enter>, signal <enter> or <esc> = abort
r -> renice process, enter PID + nice nr, <esc> = abort
W -> write to config file (saves configurations)
    NB: ~/.config/procps/toprc
q -> quit top

Summary Area Commands
1 -> toggle cores/aggregated

Task Area Commands
c -> toggle on/off full command
u -> filter on username (enter name or blank), 
    NB: possible to show all except userX with '!userX'
N -> sort by PID
P -> sort by %CPU
M -> sort by %MEM
T -> sort by Time
R -> reverse the sort of whichever sort field was chosen
L  -> locate a string , allows to grep on a command
& -> find next occurrence of string
>  -> make sort column one to right of current sort column
<  -> make sort column one to left of current sort column
NB: < and > allow to run through all metrics sorted
V -> forest, order processes according to their parent
v -> toggle hide/show children (if V) 
i -> inactive/active processes toggle
x -> column highlight toggle for current sort field
y -> row highlight toggle for current running process
z -> switch to monochrome colors
up, pgUp -> scroll up in tasks
down, pgDn -> scroll up in tasks
left, right -> scroll left/right column by column
home -> reposition to start view
end -> reposition to bottom and far right

### mpstat
$ mpstat
: show one-off details of CPU, but top is better

### free
The free command focuses on memory details broken down by Mem (RAM) and Swap (disk) with the following output:
- Mem
    - total ≈ used + free + buff/cache = full usable RAM
    - total ≈ used + available = full usable RAM (modern version)
    - used ≈ total - free - buff/cache = actively allocated by processes
    - free = idle memory (completely unused)
    - buff/cache = buffers + cache = Kernel block metadata and page caches that can be purged instantly if apps need space.
    - available ≈ estimated RAM left for new apps without triggering swap
- Swap
    - total ≈ used + free = total disk size reserved for swap 
    - used ≈ total - free = disk size actually used as swap 
    - free ≈ disk size within the swap space available 

### vmstat
Virtual Memory Statistics (vmstat) is one of the most important performance measurement tools. It provides info not just on processes but also on memory and I/O through 6 blocks:

procs — Is PC CPU-bound or waiting?
- r: running processes waiting for the CPU
    - if >cores -> overloaded e.g., r=8 on 4-core = backlog)
    - NB: nr core can be found with nproc or lscpu
- b: blocked processes waiting for disk I/O
    - if >0 -> a bottlenecked on disk (slow drive, much swapping)

memory — Is RAM enough?
- swpd: swapped memory currently in use (= swap used in $ free)
- free: unused RAM
- buff: filesystem metadata cache (dentry, inode)
- cache: page cache — file contents kept in RAM for speed
Practical: Linux aggressively uses RAM for cache — that's good, not bad. A low free with high cache is perfectly healthy. Worry when free is tiny AND cache is also shrinking!
Unit: kB (default), override with -S  k (1000 bytes), K (1024 bytes, default), m (1,000,000 bytes), M (1,048,576 bytes i.e., megabytes)

swap — The danger zone
- si: data moved into swap from RAM (KB/s)
- so: data moved out of swap back to RAM (KB/s)
Practical: If si and so are consistently >0, you're swapping. This cripples performance because disk is 100–1000× slower than RAM. It's the #1 sign you need more RAM or need to kill a memory-hungry process.

io — How busy is your disk?
- bi: blocks read from disk (KB/s)
- bo: blocks written to disk (KB/s)
Practical: high bi + high wa (see CPU) = disk is your bottleneck. High bo with no corresponding write activity on machine = another symptom of swapping.

system — Interrupts & context switches
- in: interrupts/sec (hardware + software)
- cs: context switches/sec (CPU switching between processes)
Practical: Very high cs (100k+) can mean too many processes fighting for CPU time — sometimes a sign of a runaway process or too many threads.

cpu — Where is your CPU time going?
- us: % user time — running your actual programs
- sy: % system time — OS kernel doing work for your programs
- id: % idle time — doing nothing
- wa: % I/O wait — idle CPU because it's waiting on disk
- st: % steal — hypervisor stealing CPU from your VM (only in VPS)
- gu: % guest time, % CPU time spend running KVM guest code (only in VPS)

1. High wa + high bi/bo = disk is bottleneck. Common on cheap VPS.
2. Low free + si/so >0 = running out of RAM, add swap or kill something.
3. High r (> core count) + high us = CPU overload, check what's burning cycles with top.
4. High st = your VPS provider is over committing (you're being throttled). Nothing you can do but switch provider!

$ vmstat -s      #one shot overview
$ vmstat 1 -w  # run every 1s + display wide (improves alignment)
$ vmstat 1 -w -S M
: same as above but show memory in Megabytes
$ vmstat -d
: per disk stats
________________________________________
## Process Manipulation 

### kill
$ kill -l
: shows list of all signals supported by Linux
$ kill PID
: sends default kill signal (=SIGTERM) to PID, stops gracefully
$ kill -15 PID
: same as above
$ kill -1 PID
: send SIGHUP signal to restart + reload config
$ kill -9 PID
: send SIGKILL signal, Kernel annihilates the process

### renice
Remember nice scale is -19 to 20 (higher to lower prio) with a default of 0.
$ renice 1 PID
: lower niceness from 0 to 1
$ sudo renice -10 PID
: increase niceness from 0 to -10
________________________________________
## Job Management
Putting processes in foreground (FG) and background (BG).

Example:
$ ping www.google.com > output.txt &
: run command and put in background
$ vi filename
: open filename in vi (this is a foreground process)
$ <ctrl> z
: puts running job (vi from above) to background

### jobs
$ jobs -l
: show all jobs -> ping = running (job 1), vi=stopped (job 2)
: stopped means it is alive, but not using CPU

### fg
$ fg %1
: put job nr 1 to foreground
$ <ctrl> c
: breaks off ping www.google.com process
$ jobs -l
: vi filename = stopped, still has job nr 2

### bg
$ bg %2
: puts job nr 2 in background (it runs now!)
$ fg %2 
: puts job nr 2 in foreground
$ in vi <esc> :q
$ jobs -l
: no more jobs

### Processes Locking Files
lsof, fuser, lslocks
@@@


*********************************************
# STARTUP & SHUTDOWN 


### Startup Manipulation 
@@@ sysctl


### systemd
The following processes are (often) started by systemd:
@@@

### Rebooting a system
$ sudo reboot
: reboot system immediately
$ sudo shutdown -r now
: reboot system immediately
$ sudo shutdown -r +5
: reboot system in 5 minutes


*********************************************
# NETWORK

### Network Basics
Ipv4, ipv6, TCP, UDP, portnumbers OSI layers, DNS, routing
@@@

### Network Info
@@@ ping, traceroute, ip, sar, iftop, netstat (now: ss), nmap
@@@ ipcalc
@@@ pcap
@@@ tcpdump

### Network in Linux

### Network Security 
Key network security is achieved with a firewall. 

### UFW
For Linux the Default firewall is iptables (recently replaced by nftables). The user friendly tool to manage nftables is ufw a.ka. UFW (Universal FireWall), not installed by default. The UFW does not make a distinction between the running state and the saved state: rule changes take effect immediately and are persistent.
UFW is a user friendly front-end that manipulates nftables in the back-end and nftables runs directly in the Linux Kernel. There is thus no need to use for example systemctl like in fail2ban (see below). 

$ sudo apt update && sudo apt upgrade -y
: make sure to have access to latest packages
$ sudo apt install ufw -y
: install ufw
$ sudo ufw default deny incoming
: default to block all incoming
$ sudo ufw default allow outgoing
: default to allow all outgoing
$ sudo ufw allow ssh
: CRITICAL on a remote accessed VPS else you kick yourself out.
$ sudo ufw enable
: Enables UFW and will still allow SSH (last step above)
$ sudo ufw allow 12345
: explicitly enable portnr 12345 for either UDP or TCP
$ sudo ufw allow 12345/udp
: explicitly enable portnr 12345 for UDP
$ sudo ufw allow from 1.2.3.4
: explicitly allow traffic from IP 1.2.3.4
$ sudo ufw allow from 1.2.3.4 to any port 22
: explicitly allow traffic from IP 1.2.3.4 on port 22
$ sudo ufw status
: show current status of ufw and allow/deny details 
$ sudo ufw status verbose
: same as above but verbose 
$ sudo ufw status numbered 
: give rule nr details
$ sudo ufw delete 1
: delete rule nr 1
$ sudo ufw enable
: start ufw and make aure it also starts on reboot

### Fail2ban
Fail2ban and UFW are complementary security tools that protect a Linux server in completely different ways. While UFW acts as a static shield that blocks or allows traffic based on set rules, Fail2ban acts as an automated security guard that dynamically blocks malicious IPs based on their behavior. It's main purpose is to block brute-force attacks on services like SSH. 
Because Fail2ban actually updates your firewall backend to enforce its bans, they work best when layered together rather than used as alternatives.
Fail2ban runs as a deamon, unlike UFW which is just a front end that manipulates nftables. 

NB: Running fail2ban is not necessary on a box that blocks all incoming connections in UFW. But is some ports are opened in UFW, then fail2ban has value.

$ sudo apt update && sudo apt upgrade -y
: make sure to have access to latest packages
$ sudo apt install fail2ban -y
: install fail2ban
$ sudo systemctl enable --now fail2ban
: enable fail2ban

### whois
The whois command is a tool used to look up registration details and ownership information for internet resources like domain names, IP addresses, and Autonomous System Numbers (ASNs).
whois
• Uses WHOIS Protocol through a TCP connection (typically port 43) to a specific WHOIS server.
• Queries Distributed Databases: WHOIS data is not kept in one central location. ICANN (Internet Corporation for Assigned Names and Numbers) oversees a distributed system managed by individual registries (for extensions like .com or .org) and registrars (like GoDaddy or Namecheap).
• Tracks Referrals: The client often first queries a top-level registry server (e.g., ://verisign-grs.com for .com). That registry server points the client to the specific registrar's WHOIS server where the actual record lives, allowing the client to fetch the final data block.

$ whois 12.23.34.45
: shows all details behind IP address

### Remote Actions
There are various actions between a client and a server that can be performed, but they are all ssh based (see next section) or rsync based, see [## Directories & Files ].


*********************************************
# SSH
________________________________________
## Overview
Secure Shell protocol (SSH) is so fundamental to any system administration and deserves its own dedicated section. SSH is a cryptographic network protocol used to securely connect to,  and manage remote machines over an insecure network. It replaces legacy plain text protocols like Telnet and FTP by encrypting all traffic symmetrically, including passwords, commands, data strings and files. It is specified in IETF RFC 4251. SSH has 4 layers on top of TCP/IP:
- SSH application layer: ssh, sftp, scp, port forwarding
- SSH connection layer: channels, multiplexing, flow control
- SSH authentication layer: passwords, pub/priv keys, multi-factor
- SSH transport layer: TCP port 22, key exchange, server identity, cryptography.
________________________________________
## SSH Essentials
See Linux - Theory
________________________________________
## OpenSSH
OpenSSH is the open source implementation of SSH developed by the OpenBSD project. OpenSSH has a rich set of features:
- Basic SSH connectivity (ssh user@server) with many options
- Tunneling a.k.a. port-forwarding: supporting local (ssh -L), remote (ssh -R) and dynamic SOCKS proxy (ssh -D) to route arbitrary TCP traffic through an encrypted tunnel.
- Agent forwarding: (ssh -A) 
- Privilege separate: sshd
- Certificate Authority: support

OpenSSH is composed of several essential blocks:

### Directory
OpenSSH uses the following directory for each user: ~/.ssh
This directory must have 700 file permissions.

### Keys
The OpenSSH authentication key pairs are stored in the user's SSH directory: ~/.ssh. Each key pair must have file permissions 600. There can be many key pairs with each pair called an *identity* e.g., the following shows two identities across four files:
- ~/.ssh/id_ed25519
- ~/.ssh/id_ed25519.pub
- ~/.ssh/a_key_with_a_long_name
- ~/.ssh/a_key_with_a_long_name.pub

OpenSSH also maintains Host Public keys:
~/.ssh/known_hosts. 

### Binaries
- sshd: server-side background service listening for incoming client calls, handling authentication, spawning of users sells. Most Linux systems run it by default. 
- ssh-agent: client-side background program that holds private key identities in memory. This avoids having to type a password for the private key each time.
- ssh: client-side command to initiate a SSH channel to a sshd.
- scp: client-side secure copy implementation to securely copy files.
- sftp: secure implementation of FTP.
- ssh-keygen: tool to create public/private key pairs using different cryptographic methods
-  ssh-copy-id: a script that helps installing a user's local public key to a remote server authorized_keys file (see below)
- ssh-add: tool to add private key identities to the ssh-agent
- ssh-keyscan: utility to gather public SSH host keys from different hosts to populate known_hosts automatically

### Configuration files
SSH uses the following configuration files:
- /etc/ssh/sshd_config : server-side config file for incoming sshd requests
- /etc/ssh/ssh_config : client-side config file for outgoing ssh requests
- ~/.ssh/config: user-specific config file for aliases/hosts/custom ports/identify files/timeouts etc
- ~/.ssh/authorized_keys: server-side list of public keys permitted to log in to that user account on the server
- ~/.ssh/known_hosts: client-side list of public host keys of remote servers the user has previously connected to, avoiding man in middle attacks
- /etc/ssh/ssh_host_*_key: server's own private and public host keys used to prove its identity
________________________________________
## Command: ssh-keygen
Keys a.k.a. identities are generated with ssh-keygen. It is possible to select the encryption type, force the name of the identity and provide a comment: 
$ ssh-keygen -t ed25519 -f ~/.ssh/keyname -C "a-comment"
: create ssh key type ed25519  in ~./ssh/keyname with a-comment
This creates the following identity with 600 permissions: 
- ~./ssh/keyname          : private key
- ~/.ssh/keyname.pub :  public key
  
The private key contains: actual key + a pre- and post-fix stating beginning and ending of the file.  The public key contains: cryptography method used + public key + comment.

The command ssh-keygen can also be used in liaison with host keys. Hosts are normally hashed (HashKnownHosts yes in ~/.ssh/config). However one can switch to writing hosts names in plain text (the public Hash from the server side is still stored as a Hash) by changing HashKnownHosts no in ~/.ssh/config.
Any new Host key generated will then have plan text: in other words, ~/.ssh/known_hosts can have both hashed and un-hashed entries!
________________________________________
## Command: ssh-copy-id
Once a key-pair has been generated, copy the public key to user's ~/.ssh/authorized_keys on the server using:
$ ssh-copy-id -i ~/.ssh/keyname.pub user@server
________________________________________
## Command: ssh - basic
After above commands have completed, a basic setup exists that should allow ssh.

$ ssh user@server
: connect to server with first available identity (see below on order)

$ ssh -i ~/.ssh/keyname user@server
: connect to server with specified identity

$ ssh -i ~/.ssh/keyname -o IdentitiesOnly=yes user@server
: same as above but enforce the use of only the specified identity

$ ssh alias
: connects to whatever the alias setup in ~/.ssh/config points to

$ ssh -F /dev/null -i ~/.ssh/keyname -o IdentitiesOnly=yes user@server
: only use command line options, not any config file.
NB: use ssh -F /dev/null to completely ignore SSH config files (~/.ssh/config and /etc/ssh/ssh_config) and connect using only default settings or command-line flags.
________________________________________
## Command: ssh - admin

$ ssh -G AliaS
: print out config used for AliaS based on matched blocks in ~/.ssh/config
________________________________________
## Keys: the order
The order of establishing the identity file to use is as follows:
1. ssh -i : this supersedes config files and agent keys
2. ~/.ssh/config : this supersedes agent keys
3. ssh-agent : use any loaded keys
4. default local identity files in ~/.ssh/: id_rsa, id_ecdsa, id_ecdsa_sk, id_ed25519, id_ed25519_sk in the order given and tries any that exist with a 600 file permission. 
________________________________________
## Config: ~/.ssh/authorized_keys
By default ssh looks for authorized keys in that location. This can be configured in /etc/ssh/ssh_config but there is no reason to change this.
________________________________________
## Config: ~/.ssh/config
By default ssh looks for a config file in above path. This config file can have whitespace separated keyword-argument entries that facilitate ssh connections. The location of the config file can be configured in /etc/ssh/ssh_config but there is no reason to change this. OpenSSH requires the file to be writeable only by the user (600 file permissions). The format of the config file is several blocks as follows:

# Specific server alias
Host alias_name
    HostName 123.2.3.4   #instead of IP name can be used
    User  devuser
    Port   2222
    IdentityFile ~/.ssh/prod_user_ed25519
    IdentitiesOnly yes

# Global Fallback parameters
Host *
    ServerAliveInterval 60
    AddKeysToAgent yes

With above config file, a user could run:

$ ssh alias_name
: connect to devuser@123.2.3.4 on port r 2222.

Note that multiple entries are possible and the first match will be used e.g., in a ~/.ssh/config as follows:

Host twoblocks
    HostName 127.0.0.1
    Port 2203

Host twoblocks
    User sandman
    IdentityFile …/keys/login
    ConnectTimeout 7

Host *
    User someotheruser
    ConnectTimeout 99

If someone runs this:
$ ssh -G twoblocks | grep -Ei '^(hostname|port|user|connecttimeout)'
The output is:
user sandman
hostname 127.0.0.1
port 2203
connecttimeout 7

in other words the moment there is a match of a keyword, it will use it, even if there is another match later on in the config file.
________________________________________
## Daemon: sshd
Servers in general run ssh daemon (sshd). If it does not run then:

$ sudo systemctl status sshd
: check sshd is running

$ ssh -V
: check if ssh is even installed

$ sudo apt install openssh-server
: install openssh package (if above shows it not installed)

$ sudo systemctl enable --now sshd
: run sshd now and enable on startup

$ sudo sshd -G 
: parse and print config file

$ sudo sshd -t
: tests sshd, parse config file for syntax errors, but do not start the daemon

$ sudo ssh -T 
: extended test sshd, combo of -G + -t
________________________________________
## Log Files
OpenSSH does not have a dedicated, single log file exclusively for itself. Instead, sshd and client utilities send their messages through the OS' logging and journal infrastructure (syslog or systemd).

### /var/log/auth.log  (Debian, Ubuntu, and related distributions)
Records all SSH daemon (sshd) authentication attempts, including successful logins, failed password attempts, public key acceptances, and session open/close events.

### journalctl -u ssh.service or journalctl -u sshd.service
Modern Linux distributions using systemd capture sshd output directly into the binary system journal rather than (or in addition to) flat text files. Using commands like journalctl -u ssh -f

### ssh -v -vv -vvv
The client (ssh) does not write a persistent background log file by default. Instead, diagnostic information, key-exchange steps, and handshake details are output directly to standard error (stderr) when you run the client with verbosity flags (e.g., ssh -v user@host).


*********************************************
# DEVICE MANAGEMENT

### Overview
Hardware Path (e.g., /0/100/1a.0): Indicates the physical route your computer uses to reach the hardware. It rarely changes unless you move a component to a different physical slot.
Device Node (e.g., /dev/sda): Indicates the logical interface the operating system uses to interact with the hardware. Device names can shuffle around (e.g., an external drive becoming /dev/sdb), making the hardware path a much more reliable identifier.

________________________________________
## Hardware Info

$ sudo lshw
: give verbose details of all HW installed
$ sudo lshw -short
: same but shorter, NB: -short, not --short!
$ sudo hwinfo
: extremely detailed HW information. Needs installation $ apt install hwinfo
$ sudo dmidecode
: probes the kernel for detailed info
$ sudo dmidecode -q
: same but shorter

CPU
$ sudo lscpu
: give verbose CPU details incl L1-L4 caches
$ cat /proc/cpuinfo
: give verbose CPU details,  includes details per core
$ nproc
: show nr cores

MEM
$ free -h
: show short MEM details, human readable
$ sudo dmidecode -t memory
: show MEM details
$ cat /proc/meminfo
: show MEM details. This one is quite easy to read. 

Disks
$ sudo lsblk
: show verbose disk details
$ sudo fdisk -l
: show partitions, sectors, sizes and partition tables
$ sudo hdparm -I /dev/sda
: poll SATA hard drives directly for internal model codes, serial identifiers, and active feature sets.

Buses & Peripherals
$ sudo lspci
: show all HW plugged into PCI buses, incl network chipsets and dedicated GPUs. Append -k to see which kernel module is driving each peripheral.
$ sudo lsusb
: show USB controller hubs incl external or internal USB peripheral attachments

Network
$ ip link show 
: show NIC
$ ip addr
: show NIC IP addresses incl inet4 and inet6
$ sudo lshw -C network

@@@ part of it should go to [MGT: 12.3.Assets-EDI-Linux]

Device management includes printers, disks, memory and CPU, but also keyboard and screens. Unlike previous sections, there is a subsection per device, and within each relevant details for that device. Each section explains how Linux detects the HW and what it does with it, all the way up for the user to be able to use it. This section refers to the Kernel (the decision components of Linux), details of which can be found in [## Linux].

### Device Drivers
Devices as files /dev/@@@
$ sudo lshw
: shows a list of details of all hardware on the PC
: the list includes description, capabilities and configuration

________________________________________
## Disk Management 

Adding a new drive
1. Identify disk
    $ lsblk
    : a new disk has no partition, shows up as /dev/xxx
   : in which xxx is the type of disk and its nr
2. Create partition 
    $ sudo fdisk /dev/xxx
    : opens a prompt requiring following commands
    : n, to create a new partition
    : p, to make it a primary partition (even if not used to boot from)
    : <enter> to accept dfault partition nr (1)
    : <enter> to use first and last sectors to use full disk size
    : w to write the changes to disk
3. Format partition
    $ sudo mkfs.ext4 /dev/xxx
    : create standard ext4 partition using defaults OR
    $ sudo mkfs.ext4 -L "NamE" -m 1 /dev/xxx
    : as above, but name drive NamE + reserve only 1% for root
4. Create a mountpoint
    $ sudo mkdir -p /mnt/mntpoint
    : create a dir
5. Get disk UUID
    $ sudo blkid /dev/xxx
    : shows a long id e.g.,  1234abcd-5678-efgh-ijkl-1234567890ab
6. Update /etc/fstab
    $ sudo vi /etc/fstab
    add following line:
    UUID=id  /mt/mntpoint  ext4 defaults,nofail 0
7.  Check the setup
    $ findmnt --verify --verbose
    : this checks if /etc/fstab is correctly configured
    : some sources say use $ mount -a, this is not recommended

Key commands
$ df -T /tmp/filename
: shows details of the directory /tmp
$ sudo disk -l
: show all drives and partitions
$ df -h
: shows file system, sizes and mount points
$ findmnt
: shows /dev files and mountpoints hierarchically

### Disk - NFS
@@@

### Screen
$ xrandr
: show details of screen used incl possible resolutions

### Fan
Need to install software for this
@@@

### Memory
$ sudo dmidecode --type memory
: shows details of memory on the motherboard

### Devices Management Network
See [## Network Management]


*********************************************
# PACKAGE MANAGEMENT  


NB: for "install", "remove" and "purge" options one has to use sudo.

$ sudo apt list --upgradable
: show upgradable packes
$ sudo apt update
: updates the local package index w latest versions
: always run this first!
$ sudo apt update -y
: same as above, answer all questions with 'y'
$ sudo apt upgrade
: install available upgrades of all packages. 
NB: this does not remove packages
$ sudo apt upgrade -y
: same as above, answer all questions with 'y'
$ sudo apt update -y && sudo apt upgrade -y
: !!! combined above, always run this first
$ sudo apt install curl
: will do the necessary to install package curl
$ sudo apt remove curl
: will remove package curl
NB: user config files remain, in case remove was a mistake
$ sudo apt purge curl
: will completely remove curl incl user configurations
$ apt search word
: search local repo index to locate packages related to word
$ apt show curl
: show details of a package
$ apt show -a curl
: show all details of a package (few more lines)
$ apt list --installed
: show all installed packages
$ sudo apt list --installed
: find which packages are installed
$ sudo apt autoremove
: removes dependencies that are not used anymore 

### dpkg Basics
dpkg is the lower level tool. This is used for specific actions:
$ dpkg -l
: shows a list of installed packages
$ sudo tail -f /var/log/dpkg.log
: find when Packages Were Installed

### Snap Packages
Canonical (the company that owns Ubuntu) came up with a different version of package management using snap. Snap is composed of four pillars. 

Snap file
Essentially a SquashFS filesystem, a read-only, highly compressed single image using advanced algorithms like zstd, lz4, xz and gzip. Inside the package are:
- Binary: the actual code
- Dependencies: libraries, runtimes like Python or node.js
- Metadata (snapcraft.yaml) 

Daemon (snapd)
@@@


*********************************************
# LOGGING 


### Essential Commands for Viewing Logs
Because different logs use different formats, administrators rely on specific utilities to inspect them:
- journalctl: Queries the systemd binary journal. Examples below
- dmesg: Instantly reads the raw kernel ring buffer to troubleshoot hardware or boot states. 
- tail -f /var/log/auth.log: Continuously streams updates from a plaintext log file.
- grep "error" /var/log/syslog: Searches text logs for matching string parameters

### Logrotate
If left completely unmanaged, text-based log files would continuously grow until they consumed the machine's entire disk partition. To prevent this, Linux uses a background utility called logrotate. Driven by configurations in /etc/logrotate.conf, it runs automatically at regular intervals (like daily or weekly) to archive current logs, compress older entries into .gz archives, and permanently delete the oldest records to clear space.

### Journalctl
The journalctl command is the standard tool for querying and displaying logs collected by systemd on modern Linux distributions. Run these commands with sudo if you need access to restricted system-wide entries.

Alternatively, by running the following command one can see all system logs without using sudo each time:

$ sudo usermod -a -G adm,systemd-journal username
: if this command has been run, using sudo in below examples is not necessary.

Basic
$ journalctl
: show all log messages (oldest first)
  
$ journalctl -r
: show log messages in reverse order (newest first)
  
$ journalctl -xe
: show most recent messages (-e) with extra context (-x)
  
$ journalctl -f
: follow log in real-time, similar to tail -f
  
$ journalctl -n 50
: show only the last 50 lines
  
Filtering by Units, Binaries
$ sudo journalctl -u ssh
: show only log entries for systemd unit ssh
NB: sudo because ssh is not a processed owned by yourself

$ sudo journalctl -u ssh -f
: same, but real-time
  
$ sudo journalctl -k  OR $ journalctl --dmesg
: show all kernel messages

$ sudo journalctl _PID=1234
: show all messages in relation to a Process PID

$ sudo journalctl _UID=1000
: show all messages in relation to a User ID

$ sudo journalctl /usr/bin/bash
: show all messages related to an executable's path

Filtering by Time
$ sudo journalctl --since '1 hour ago'
: show all messages since 1 hour

$ sudo journalctl --since 'yesterday' --until '2 hours ago'
: show all messages since yesterday and until 2 hours ago

Filtering by Severity and Keywords
Filter using syslog priority levels: 0 = emerg, 1 = alert, 2 = crit, 3 = err, 4 = warning, 5 = notice, 6 = info, 7 = debug.

$ sudo journalctl -p err   OR   $ sudo journalctl -p 3
: show only messages of priority 3 = err

$ sudo journalctl -p err --since 'yesterday' --until '2 hours ago'
: same, but in a time window

$ sudo journalctl -p warning..err   
: show all errors in a range of priority from warning to error 
NB: the order of the range does not matter

Formatting
$ sudo journalctl -p warning..err  -o 'jason-pretty' OR
$ sudo journalctl -p warning..err  -o jason-pretty
: with or without quotes is same. Use json instead of lines. 


*********************************************
# TIMED EVENTS
Linux performs recurring tasks using the cron daemon and systemd timers. These background services read user-defined or system-defined schedules and execute commands or scripts automatically at specified intervals.

### Cron (Traditional Method)
cron is the most widely used built-in utility for time-based scheduling. It runs continuously in the background, checking configuration files (crontabs) to see if any tasks are scheduled to run. A cron job is written on a single line using a specific 5-field syntax that defines exact timing: 
Min, Hour, Day of month, Month, Day of week, command:
0 2 * * * /path/to/backup_script.sh 
runs backup script at 2:00 AM every single day

$ crontab -e
: edit or create list of tasks
$ crontab -l
: view currently scheduled tasks

### Systemd Timers (Modern Alternative)
Modern Linux distros (Ubuntu, Debian, and RHEL) default to using systemd. It is a feature-rich replacement for cron.
Instead of a single text file, a systemd timer uses a dedicated unit file (ending in .timer) that is tied to a service file (ending in .service).
It provides better, native logging (using journalctl), handles delayed or missed jobs (e.g., if a laptop was asleep when the job was supposed to fire), and allows for precise execution after specific system events.

$ systemctl list-timers 
: show all active timers and when they will run next

@@@ update with examoke if own timers

### Complementary Tools
- Anacron: works alongside cron on laptops and desktops that are frequently powered off. Instead of executing at an exact time, it ensures jobs intended to run daily or weekly are executed as soon as the machine is turned on.
- At command: used specifically for one-time tasks (e.g., "run script in 3 hours") rather than recurring task (may require installation $ apt install at)


*********************************************
# TROUBLESHOOTING

### Performance 
@@@

### Non-Linux
maCOS
Homebrew @@@

*********************************************
# HOUSEKEEPING
See
https://share.google/aimode/BelBgtGr8wIapOqeQ


### Security Patches


*********************************************
# BASH PROGRAMMING 
  
Bash Programming shows how Bash can be used to write programs a.k.a. Bash Scripts. 

- Bash version
- Running Bash Scripts
- Variables Revisited 
- Quoting Revisited 
- Parameter Passing
- Arrays

@@@
&& and ||
read builtin
@@@
________________________________________
##Bash Version
Below is relevant as of Bash Version @@@
________________________________________
## Running Bash Scripts
A bash script is any file that is defined as being a script to be run through the bash engine. 

### Shebang 
A specific first line that tells all lones. Elow need to be executed by bash.

#!/usr/bin/bash
: says the code below the 
#!/usr/bin/env bash
: same as above, but avoids issues if bash is not in /usr/bij

### Basics
$ scriptname
: executes script name, if script is located in any of $PATH


### Debugging options 
$ bash -x script.sh
: runs script in debugging mode 
________________________________________
## Variables Revisited 

UPPER case for constants
lower case for actual variables
Multiple words variables_using_underscore
@@@ local var 

________________________________________
## Quoting Revisited
See also: 
https://www.linuxteck.com/bash-quoting-rules-for-cleaner-shell-scripts/
See also [## Quoting] in [# BASH BASICS].

Common rules for quoting including variable isolation:
VAR=value
DIRPATH=$HOME/some path
OPTIONS='-long --verbose --something-else'

Always best to use:
command ${OPTIONS} "${DIRPATH"
NEW="${VAR}"
________________________________________
## Parameter Passing 
$@, $0, $*

Assume a command is run:
./command "first" "second arg" "third"

"$@" (quoted): "first", "second arg", "third" -> 3 words

"$*" (quoted): "first second arg third" -> 1 word

$@ (unquoted): first second arg third -> 4 words

$* (unquoted): first second arg third -> 4 words

Best is to always use "$@".
________________________________________
## Arrays

________________________________________
## File Information 

basename
readlink

________________________________________
## Signal trapping and graceful exit incl cleanup

Error Handling dir any given xommand

@@@ good website logging
https://dev.to/vaiolabs_io/logging-your-steps-3afa

trap log_to_file ERR

Functions w/o output
Functions w output
Conditional statement 
Loop statement 
Graceful exit 
Here document


________________________________________
## Header Files
Bash does not have a native logic of modules like Python or header files like in C. However, it is possible to write something that achieves the same: a bash file e.g. helper.sh with functions and then execute that within the final bash script:
# Include helper
. ~/lib/helper.sh || echo "Cannot find requested library"






Temporary 
Temporary 


The text listed in the selected region provides 10 excellent websites for Linux users, administrators, and learners to help with scripting, documentation, software management, and learning Linux.
Here is a clean, organized breakdown of the websites mentioned in the image and what they do:

Shell Scripting & Command Utilities

• ExplainShell – Breaks down complex or confusing terminal commands argument by argument.
• ShellCheck – Automatically finds bugs, syntax issues, and common mistakes in your shell scripts.
• cheat.sh – Fetches concise, practical command examples directly from your terminal.

Practice & Linux Learning

• Webminal – Let's you practice Linux commands in a web browser without installing anything.
• DistroSea – Allows you to test-drive various Linux distributions directly online from your browser.
• Linux Journey – Offers a structured, interactive course to learn Linux fundamentals step-by-step.

Documentation & Compatibility

• Arch Wiki – Serves as one of the most comprehensive and highest-quality Linux documentation resources available.
• ProtonDB – Checks the compatibility and performance of Windows games running on Linux via Proton.

Software & Package Management

• Repology – Compares software package versions across hundreds of different Linux distributions.
• Flathub – Works as the primary app store to discover and install Flatpak applications.



