First of all, let's know the main folders of Linux's filesystem:

- */bin*: stores essential commands accessible to all users, the executables for commands such as `ls` are stored here.
- */boot*: stores the configuration information for the boot loader as well as the initial ramdisk for the boot sequence.
- */dev*: holds the location for devices to represent pieces of hardware, such as hard drives and sound cards.
- */etc*: stores the configuration files used in the system. For example, the configuration for Samba, which handles cross-platform networking.
- */home*: each user account gets its own directory underneath this directory for storing personal files.
- */lib*: stores the libraries needed for other binaries.
- */media*: serves as a place for removable media to be mounted. If you insert a new media (such as a flash drive), you'll find it underneath this directory.
- */mnt*: is used for manual mount points. The `/media` folder is generally used instead, and this directory still exists as a holdover from the past.
- */opt*: additional programs can be installed here.
- */proc*: you'll find virtual files that represent processes and kernel data.
- */root*: the home directory for the root account.
- */sbin*: consists of superuser program binaries.
- */tmp*: the place for temporary files.
- */usr*: this is the directory where utilities and applications can be stored for use by all users, but it's not modified directly by users other than the `root` user.
- */var*: this is the directory where continually changing files, such as printer spools and logs, are stored.
