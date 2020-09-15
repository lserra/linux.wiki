How to get help about the command:

- *man*: to know more about command and how to use it, we can use this command. It shows us the manual pages of the command. For example: 

```shell
$ man cd
``` 

Shows us the manual pages of the `cd` command. Another way to know how to use command is typing in the command name and the argument helps it show which ways the command can be used, like this:

```shell
$ cd –help
```

- *echo*: this command helps us move some data, usually text into a file. For example, if you want to create a new text file or add to an already made text file, you just need to type:

```shell
$ echo Hello, this is a test! >> test.txt
```

Also, the `echo` command helps us see the value of an environment variable. For example, if you want to know the values in the PATH environment variable, you just need to type:

```shell
$ echo $PATH
```

- *cat*: this is the command to display the contents of a file.

```shell
$ cat test.txt
```

But if the file is very large, we can use `head -n` or `tail -n` commands. For example, if you want to display the 10 first rows, you just need to type:

```shell
$ head -10 large_file.txt
```

If you want to display the last 10 first rows, you just need to type:

```shell
$ tail -10 large_file.txt
```

- *chmod*: we can use this command to make a file executable and to change the permissions granted to it in Linux. Let's suppose that we have a python script named "tpod.py" on the computer. And we'll need to run this script every day at 9 am. To make this file a file executable, we can use the command this way:

```shell
chmod +x tpod.py
```

Or 

```shell
chmod 755 tpod.py
```

To give it root permissions for root executable, we can use:

```shell
sudo chmod +x tpod.py
```