## Overview 

List:
* add to path <code>export PATH=$PATH:PATH_TO_ADD</code>

{|
! Need !! Syntax 
|-
| Show (physical) location || <code> pwd -P </code> || 
|-
| Change owner || <code> chown OWNER FILE </code> || 
|-
| Soft link || <code> ln -s TARGET LINK_NAME </code> (--symbolic) || 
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

= Structure =
[http://www.pathname.com/fhs/ Full]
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

= Mount =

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

= List (ls) =
General:
* list: <code> -l </code> (l for list)
* sort
** default is alphanumeric, ignoring hidden file dot prefix
** reverse order: <code> -r </code> (r for reverse)
** by modification time, newest first : <code> -t </code>
* include hidden files: 
** include: <code> -a </code> (a for all) 
** sort them first <code> LC_COLLATE=C ls -a </code>
* show file type: <code> -F </code>
** <code> / </code> : directory 
** <code> * </code> : executable
** <code> @ </code> : symbolic link
*** others (IPC)
**** <code> | </code> : pipe
**** <code> = </code> : socket
**** <code> > </code> : door

== enhance output ==
List
* in list
* directories blue and DIRECTORY_NAME/
* readable size
* print only file modification date and file name
* aligned

Gives
<code>alias ls='ls -lFh --color=always | awk '\''{print $5,$6,$7,$8,$9}'\'' | column -t'</code><br/>

= Backup =

https://phoenixnap.com/kb/linux-create-partition

List:
* identity your device, eg. sdd
* create partition table on device
** "sudo parted"
** select device: "select /dev/sdd"
** check for existing partition: "print"
** if any partition, remove it using its number: "rm 1"
** create partition table: "mklabel gpt"
** check: print should display "Partition Table: gpt"
* create partition
** "mkpart primary ext4 1MB 1000GB"
** check with "print": ext4 partiton shall exist
** save with "quit"
* create file system
** sudo mkfs.ext4 /dev/sdd1
** check message is "Writing superblocks and filesystem accounting information: done"
* mount 
** create mountpoint: mkdir $HOME/mountpoint
** mount read/write for ?: "sudo mount --types auto --options rw /dev/sdd1 $HOME/backup"
** try writing a file: "touch $HOME/backup/test"
* copy files
** cp
*** create folder: "sudo mkdir $HOME/backup/2022-11-21"
*** copy directory tree: "sudo cp --recursive $HOME/data $HOME/backup/2022-11-21"
*** monitor with glances
** give user access to files (current owner is root)
*** easy: "chown username $HOME/backup"
*** read/write for everyone: "chmod --recursive a=rw $HOME/backup/2022-11-21"
*** read/write for specific user: "setfacl --recursive -m u:username:rwx $HOME/backup/2022-11-21"
** tar https://docstore.mik.ua/orelly/unix3/upt/ch10_13.htm
** rsync



## locally

### cp

Copy
- recursively
- preserve timestamp

```shell
cp --archive --verbose $SOURCE_FOLDER $DESTINATION_FOLDER
```

https://unix.stackexchange.com/questions/56047/progress-information-via-pv-for-directory-copy

### rsync

Copy
- recursively
- preserve timestamp

Display progress for whole transfer, not per-file basis
```shell
rsync --archive --info=progress2 $SOURCE_FOLDER $DESTINATION_FOLDER
```

## remotely

### ssh
```terminal
ssh $USERNAME@$HOSTNAME -p$PORT
```


### scp

[Tutorial](https://www.hostinger.com/fr/tutoriels/comment-utiliser-la-commande-scp-linux#Points_a_surveiller)

Use SSH key for authentication or password

Will create target folder if not exists

To copy
- from a remote server to another remote server
- folders, recursively
- preserving timestamp
```shell
scp -r -p $SOURCE_USERNAME:/$SOURCE_FOLDER $TARGET_USERNAME@TARGET_HOSTNAME:/$TARGET_FOLDER
```

To copy
- from a local server to another remote server
- folders, recursively
- preserving timestamp
```shell
scp -r -p $SOURCE_FOLDER $TARGET_USERNAME@TARGET_HOSTNAME:/$TARGET_FOLDER
```