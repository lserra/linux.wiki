- *nohup*: to run a command in the background and make it immune to hangup signals. For example, let's assume that we need to leave a command or script running on a remote server, but you cannot remain connected via `ssh` for the entire run time. So, to make it possible we can use this command this way:

```shell
$ nohup ./tpod.py &
```

The `&` symbol at the end of the command instructs the bash to run this command in the background. The output of this command will be saved in the file `nohup.out`, which will be created in the current directory (where the command was executed). To save the output to a file named file, we can use:

```shell
$ nohup ./tpod.py > results.txt
```

- `scp`: this command allows you to transfer files from a **local** machine to a **remote** computer and vice-versa. We can use this command this way:

```shell
scp local_file.txt remote_user@remote_machine:remote_path
```

Use the command below to transfer a file from a **remote** computer to your **local** machine:

```shell
scp remote_user@remote_machine:remote_path local_path
```

- `ssh`:

- `tar`: