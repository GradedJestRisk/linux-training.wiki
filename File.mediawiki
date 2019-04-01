This should be sorted by sed, awk .. it'll be done one day <br/>
Overview:
* list all files from a folder in a file <code> ls [FOLDER] > [FILENAME] </code>
* delete a line matching a pattern <code>  sed -i '/[PATTERN] /d' [FILENAME] </code>
* add string to start of each line <code> sed -e 's/^/[STRING_TO_ADD]/' -i [FILENAME]</code>

= Search =
== file==
<code> find <LOCATION> <CRITERIA> <VALUE> </code>
eg:
* name: <code> find /usr -name home </code> 
* name extension: <code> find /usr -name "*.sh" </code> 

== file content ==
<code> grep <PATTERN> <FILE> </code>
eg:
* <code> grep hello HelloWorld.sh </code> 
