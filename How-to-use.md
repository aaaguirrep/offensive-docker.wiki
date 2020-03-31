How to use pentest tools inside docker image

### CrackMapExec

Enter to CrackMapExec directory and run:

```bash
$ cd /tools/CrackMapExec
$ pipenv install
$ pipenv shell
$ python setup.py install
$ cme smb x.x.x.x (Example)
```