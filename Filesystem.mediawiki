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
