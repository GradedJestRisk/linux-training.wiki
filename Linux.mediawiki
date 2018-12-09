= General =
RTFM : <code> man COMMAND_NAME </code> <br>
{|
! Need !! Syntax 
|-
| Change owner || <code> chown OWNER FILE </code> || 
|-
| Soft link || <code> ln -s TARGET LINK_NAME </code> || 
|-
| Create folder || <code> mkdir FOLDER_NAME </code> || 
|-
| Delete file || <code> rm FILE_NAME </code> || 
|-
| Delete folder || <code> rmdir FOLDER_NAME </code> || 
|-
| Delete folder and contained files || <code> rm -rf HEAD_FOLDER_NAME </code> || 
|-
| Find file by name || <code> find STARTING_PATH -name FILTER </code> || 
|}

== Startup ==
All mount element in <code>/etc/fstab</code> are mounted on startup (except those with noauto option).

== Terminal ==
Get default terminal (look for *) <br/>
<code> sudo update-alternatives --config x-terminal-emulator </code> <br/>
Default config file is <code> ~/.bashrc </code>, loaded at terminal start </br>

===Aliases===
Add alias <br/>
<code>alias ALIAS_NAME='COMMAND'</code><br/>

List aliases <br/>
<code>alias</code><br/>

Remove alias <br/>
<code>unalias ALIAS_NAME</code><br/>

List
* in list
* directories blue and DIRECTORY_NAME/
* readable size
* print only file modification date and file name
* aligned

<code>alias ls='ls -lFh --color=always | awk '\''{print $5,$6,$7,$8,$9}'\'' | column -t'</code><br/>


Last 5 modified files <code>ls -ltr | tail -5</code>
Get total size of files in directory matchin pattern <code>  du -csh *temp* | tail -1 | cut -f 1 </code>

Run without alias<br/>
<code> \command</code><br/>

=== Command prompt===
Alter PS1 variable in  <code> .bashrc  </code> <br/>
<code> PS1='\u \w $ '</code> => <code>USER_NAME WORKING_DIRECTORY $ </code>

To format the prompt, use ASCII escape sequence <br/>
{|
|+ Use escape 
! Open !! Body !! Close !!
|-
|  <code> \[ </code>  || <code> ESCAPE_SEQUENCE </code> || <code> \] </code>   ||
|}

Here's the codes <br/>
{|
|+ Escape sequence
! Need !! Syntax !! Full (use around $foo) !!
|-
| red   || <code> \e[31m </code> || <code> \[\e[31m$foo\] </code> ||
|- 
| blue  || <code> \e[36m </code> || <code> \[\e[36m$foo\ </code> ||
|- 
| bold  || <code> \e[1m  </code> || <code> \[\e[1m$foo\ </code> ||
|- 
| reset || <code> \e[0m </code>  || <code> No use with $foo </code> ||
|}

Always add <code> \[\e[0m\] </code> at end of PS1

[http://misc.flogisoft.com/bash/tip_colors_and_formatting Full list of escape codes]

To get local-function feedback
<code> PS1='$(FUNCTION_NAME) :'</code> 

To dynamically return color-code
<pre> 
set_bash_prompt(){
    PS1="[\w] $(COLORCODING_FUNCTION_NAME) \$ "
}
PROMPT_COMMAND=set_bash_prompt
</pre>

== Processes ==
Identify the binary location of a command <br/>
<code>which COMMAND_NAME</code> <br/>

== Logon ==

All commands in <code>~/.bash_profile</code> are executed at logon (in Ubuntu, use <code>’~/.profile`</code>) <br/>
To get the full list, use <code> echo exit | strace bash -li |& less | grep '^open' </code> <br/>
= Files =

== Filesystem ==
[http://www.pathname.com/fhs/ Reference]

{|
|+ Special
! Need !! Syntax 
|-
| Root || <code> / </code> || 
|-
| Current || <code> . </code> || 
|-
| Parent || <code> .. </code> || 
|-
| Home || <code> ~ </code> || 
|-
|}

{|
|+ Wide-used
! Find !! Place
|-
| User data || <code> /home/USER_NAME </code> || 
|-
| User mounts || <code> /media/USER_NAME </code> || 
|-
| Non-standard application || <code> /usr/local/bin </code> || 
|-
| Temporary data || <code> /tmp </code> || 
|-
|}

Get disk usage: <code>df</code>

== Show file ==

Show all: <code>more</code>

Show tail/head: <code>tail</code> <code>head</code>

== Convert==
<code> iconv -f "windows-1252" -t "UTF-8" import.csv | sponge import.csv </code>

= Scripting =
Using bash..
[https://google.github.io/styleguide/shell.xml Google Bash coding conventions]
[http://www.tldp.org/LDP/abs/html/ Bash advanced Guide]

==Hello, world !==
Create source file helloworld.sh
<pre>
#!/bin/bash
echo "hello world"
</pre>

Execute:
* <code> sh helloworld.sh </code>
* <code> sudo chmod +x helloworld.sh; ./helloworld.sh </code>

== Source ==
<pre>
constants
functions
main_function
</pre>

== Basics ==
{|
|+ Variable
! Need !! Syntax !! Output !!
|-
| Declare variable (optional) || <code> def variable_name </code> || 
|- 
| Assign variable || <code> variable_name=Foo  </code> || 
|-
| Use variable ||  <code> printf "variable_name is $variable_name  </code> || <code> variable_name is Foo  </code>
|}

== Strings ==

{|
|+ Strings
! Need !! Syntax !! Output !!
|-
| Check if string is null || <code> [[ -z "${variable_name}" ]] </code> || 
|-
| Check if string is not null || <code> [[ -n "${variable_name}" ]] </code> || 
|}

== Control flow ==
{|
! Need !! Syntax 
|-
| Test || 
<pre> 
if [ CONDITION ] then
   ACTION 
else 
   ACTION 
fi </pre>  
|-
| Infinite loop || while true; do foo; sleep 2; done
|}

== File descriptors ==
{|
|+ Description
! Name !! Number!!
|-
| 0 || stdin ||
|- 
| 1 || stdout ||
|-
| 2 || stderr ||
|}

{|
|+ Use
! Need !! Syntax!!
|-
| Redirect and append stdout to file FILENAME || <code> 1>>filename </code>
|-
| Redirect both stdout and stderr to file FILENAME || <code> &>FILENAME </code>
|-
| Redirects stderr to stdout. || <code> 2>&1 </code>
|}

[ https://www.tldp.org/LDP/abs/html/io-redirection.html More on this ]
== Function ==

{|
|+ Function
! Need !! Syntax!!
|-
| Declare || <code> function function_name() { (..) } </code>
|-
| Access parameter || <code> if [[ $1 = "foo" ]]</code>
|-
| Call with parameter || <code> $bar = function_name $foo </code>
|}

== Quickies==
<code> while sleep <TIME_SECONDES>; do <COMMAND>; done; </code>

= Filesystem =

== Structure ==

{|
|+ Structure
! Path !! Content !!
|-
| /snap || containerized applications || 
|-
| /home || user-specific data (not programs) || 
|-
| /media || user-specific mounted data (not programs) || 
|}

== Mount ==

View mount points

<code># df</code> or <code># mount</code>

Mount

Step 1: Get UUID

Input <code>sudo blkid /dev/sda1</code>

Output <code>/dev/md127: LABEL="data" UUID="13f99b52-(..)-a6a47f400303" TYPE="ext4"</code>

Step 2: Mount

<code># sudo mount --uuid DEVICE_UUID -t TYPE -o OPTIONS DESTINATION_DIR</code>

Unmount

Grateful <code># sudo umount DESTINATION_DIR -l</code>

Forceful <code># sudo umount -f DESTINATION_DIR</code>

= Install =

== snaps ==

{|
|+ Commands
! Goal !! Command !!
|-
| look for eclipse || snap find eclipse || 
|-
| install eclipse || snap install eclipse || 
|-
| run eclipse || eclipse || 
|-
| display all snaps || snap list || 
|-
| switch to eclipse beta channel || snap refresh eclipse --beta || 
|}

= Process =

==Start==
Background/Foreground:
* start process in background <code> <COMMAND> & </code>
* bring process in foreground <code> fg <PROCESS_ID> </code>

Ignore signals:
* make a process ignore SIGHUP signal <code> nohup <COMMAND> </code>
* make a process ignore SIGHUP signal, and allow logout (redirect input to NULL, output and error to separate files) <code> nohup <COMMAND> > <OUTPUT_FILE> 2> <ERROR_FILE> < /dev/null  </code>
* make a process ignore SIGHUP signal, and allow logout (redirect input, output, error to NULL) <code> nohup <COMMAND> >/dev/null 2>&1 </code>

= Resource management =
==processes==
List processes running in background :<code> jobs </code>

View process tree of an user
<pre>
pstree -u <USER>
(..)
init─┬─atd
     ├─console-kit-dae───63*[{console-kit-da}]
     ├─crond
(..)
</pre>


==load average==
Show load average for 1, 5, 15 minutes.
<pre>
uptime
11:00:02 up 104 days, 23:08,  7 users,  load average: 1.01, 1.05, 0.66
</pre>

Get load average each minute: <code> while sleep 60; do uptime; done; </code>

==IO==
Handful:
* IO wait (wa) given by vmstat: time spent by CPU waiting for IO
* get all processes waiting for IO<code> watch -n 1 "(ps aux | awk '\$8 ~ /D/  { print \$0 }')" </code>
* get IO wait for last 5 secondes <code> sar 5 | awk '/all|iowait/{print $7}'  </code>
