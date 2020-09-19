The Linux “tar” stands for tape archive, which is used for a large number of Linux/Unix system administrators to deal with tape drives backup. The tar command used to rip a collection of files and directories into a highly compressed archive file commonly called tarball or tar, gzip and bzip in Linux. The tar is the most widely used command to create compressed archive files and that can be moved easily from one disk to another disk or machine to machine.

Now let's know various **tar command** examples including how to create archive files using (tar, tar.gz, and tar.bz2) compression, how to extract archive file, extract a single file, view the content of a file, verify a file, add files, or directories to the archive file, estimate the size of tar archive file, etc.

- Create `.tar` Archive File

```shell
$ tar -cvf backup-14-09-2020.tar /home/myfolder/
```

What does mean each option that we have used in the above command for creating a `.tar` archive file?

- c – Creates a new .tar archive file.
- v – Verbosely show the .tar file progress.
- f – File name type of the archive file.

To create a compressed **gzip** archive file we use the option as z. (Note: `tar.gz` and `tgz` both are similar).

- Create `tar.gz` Archive File

```shell
$ tar cvzf backup-14-09-2020.tar.gz /home/myfolder/
```

To extract a `tar` file, just use the following command. 

- Extract `tar` Archive File

```shell
$ tar -xvf backup-14-09-2020.tar
```

In this case, we are using the option **x** (extract). If you want to extract in a different directory then use the option `-C` and the path of the directory. For example:

```shell
$ tar -xvf backup-14-09-2020.tar -C /home/myfolder/14092020/
```

To uncompress the `tar.gz` archive file, just run the following command. If would like to uncompress in a different directory then use the option `-C` and the path of the directory, as we showed in the above example.

- Extract `tar.gz` Archive File

```shell
$ tar -xvf backup-14-09-2020.tar.gz -C /home/myfolder/14092020/
```