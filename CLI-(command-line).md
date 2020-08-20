The Linux command line is a text interface to your computer. Often referred to as the shell, terminal, console, prompt, or various other names, it can give the appearance of being complex and confusing to use.

So, basically, a shell is a program that receives commands from the user and gives it to the OS to process, and it shows the output. Linux's shell is its main part.

Now let's know the commands most used in Linux to work with folders and files. To do that we should use the `Terminal` of Linux.
To open the `Terminal`, you can press `Ctrl+Alt+T`, or press `Alt+F2`, and type `gnome-terminal`, and press `enter`.

- *touch*: this command is used to create a file. It can be anything, from an empty text file to an empty zip file. 

```shell
$ touch new_file.txt
```

> **The importance of case**:
> Be extra careful with case when typing in the command line.
> Typing `TOUCH` instead of `touch` will produce an error, but sometimes the wrong case can result in a command appearing to run, but not doing what you expected.
> We’ll look at case a little more below but, for now, just make sure to type all the following lines in exactly the case that’s shown.

- *rm*: use this command to delete **files**. Use `rm -r` to delete **folder**. It deletes both the folder and the files it contains when using only the `rm` command.


```shell
$ rm new_file.txt
$ rm -r /DIY
```

- *mkdir*: when you need to create a new **folder**. For example, if you want to create a new **folder** called “DIY”, then you can type:

```shell
$ mkdir DIY
```

But, if you want to create a new **folder** called “DIY Hacking”, then you can type:

```shell
$ mkdir DIY\ Hacking
```

- *rmdir*: this command deletes a **folder**. But, in this case, this command can only be used to delete an empty folder. To delete a folder containing files, you must use `rm -r`.

```shell
$ rmdir DIY\ Hacking
```

- *mv*: use this command to move files from folder to another folder. 

```shell
$ mv /DIY/new_file.txt /DIY\ Hacking/
```

But, we can also use the `mv` command to *rename* a file. For example, if we want to rename the file `new_file.txt` to `old_file.txt`, we can use:

```shell
$ mv new_file.txt old_file.txt
```

- **cp**: this command is used to copy files from folder to another folder. It takes two arguments: the first is the location of the file to be copied, the second is where to copy.

```shell
$ cp /home/new_file.txt /DIY/
```

Like the `mv` command we can also use the `cp` command to *rename* a file:

```shell
$ cp /home/new_file.txt /DIY/old_file.txt
```

- *ls*: with this command, we can know what files are in the folder you are in.

```shell
$ ls
```

Also, we can see all the hidden files by using the command `ls -a`.

- *cd*: we use this command to go to a specif folder. For example, if you are in the `home` folder, and you want to go to the `DIY` folder, then you can type:

```shell
$ cd DIY
```

Remember that all commands are *case sensitive*, and is very important you type the name of the folder exactly as is. Now let's suppose that we have a folder called **Projects**. In this case, when you type:

```shel
$ cd projects
```

We will get an error saying that the folder `projects` does not exist. Now another example, we want to go to the folder `DIY Hacking`

```shel
$ cd DIY Hacking
```

So, again we will get an error saying that the folder `DIY Hacking` does not exist. To solve this issue, we can use a backward slash. That is, we can use:

```shel
$ cd DIY\ Hacking
```

This happens because spaces are denoted like `cd`. And, it takes you to the `home` folder. To go back from a folder to the folder before that, you can type `cd ..`. The two dots represent back.

- *find*: search for files in a directory hierarchy. The general form of the command is: `find (starting directory) (matching criteria and actions)`. This command will begin looking in the starting folder you specify and proceed to search through all accessible subfolders. You may specify more than one starting directory for searching. You have several options for matching criteria: 

```shell
$ find . -name *.txt -atime 7
$ find . -name new_file -mtime 7
```

For the first example, is searching for files was *accessed* 7 days ago: `-atime n`. For the second example, is searching for files was *modified* 7 days ago: `-mtime n`.

- *pwd*: when you want to know which path you are in, you can use this command (`pwd = print work directory`). It gives us the absolute path, which means the path that starts from the root. The root is the base of the Linux file system. It is denoted by a forward slash `/`. The user folder is usually something like `/home/username`.

```shell
$ pwd
```

