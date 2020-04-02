How to use pentest tools inside docker image.

### CrackMapExec

Enter to CrackMapExec directory and run:

```bash
$ cd /tools/CrackMapExec
$ pipenv shell
$ python setup.py install
$ cme smb x.x.x.x (Example)
```

### SMBMap

Enter to SMBMap directory and run:

```bash
$ cd /tools/smbmap
$ pipenv --python 3.6
$ pipenv install
$ pipenv shell
$ ./smbmap.py -H x.x.x.x -u username -p password (Example)
```