How to use pentest tools inside docker image.

### CrackMapExec

Enter to crackmapexec directory and run:

```bash
$ cd /tools/CrackMapExec
$ pipenv shell
$ python setup.py install
$ cme smb x.x.x.x (Example)
```

### Impacket

Enter to impacket directory and run:

```bash
$ cd /tools/impacket
$ pipenv --python 3.6
$ pipenv install
$ pipenv shell
$ cd examples
$ ./GetNPUsers.py contoso.com/john.doe -no-pass
```