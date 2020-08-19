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

- *rmdir*: this command deletes a **folder**. But, in this case, this command can only be used to delete an empty folder. To delete a folder containing files, you must use `rm`.

```shell
$ rmdir DIY\ Hacking
```

- *mv*: use this command to move files from folder to another folder. 

```shell
$ mv /DIY/new_file.txt /DIY\ Hacking/
```

But, we can also use the `mv` command to *rename* a file. For example, if we want to rename the file “new_file.txt” to “old_file.txt”, we can use:

```shell
$ mv new_file.txt old_file.txt
```

- **cp**: use this command to copy files from folder to another folder. It takes two arguments: The first is the location of the file to be copied, the second is where to copy.

```shell
$ cp /home/new_file.txt /DIY/
```

Like the `mv` command we can also use the `cp` command to *rename* a file:

```shell
$ cp /home/new_file.txt /DIY/old_file.txt
```