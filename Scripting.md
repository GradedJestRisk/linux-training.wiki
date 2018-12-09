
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

