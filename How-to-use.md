How to use pentest tools inside docker image.

### CrackMapExec

Enter to crackmapexec directory and run:

```bash
$ cd /tools/windows/CrackMapExec
$ pipenv install
$ pipenv shell
$ python setup.py install
$ cme smb x.x.x.x (Example)
```

### Crowbar

Enter to crowbar directory and run:

```bash
$ cd /tools/brute\ force/crowbar
$ pipenv --three
$ pipenv shell
$ pipenv install paramiko
$ ./crowbar.py --help
```

### WAFW00F

Enter to WAFW00F directory and run:

```bash
$ cd /tools/discovery/wafw00f
$ pipenv --three
$ pipenv shell
$ python3 setup.py install
$ wafw00f -l
```

### Photon

Enter to Photon directory and run:

```bash
$ cd /tools/crawler/photon
$ pipenv --three
$ pipenv install
$ pipenv shell
$ python3 photon.py
```

### XSStrike

Enter to XSStrike directory and run:

```bash
$ cd /tools/owasp/XSStrike
$ pipenv --three
$ pipenv install
$ pipenv shell
$ python3 xsstrike.py
```

### GitGraber

Enter to gitGraber directory and run:

```bash
$ cd /tools/git\ repositories\gitGraber
$ pipenv --three
$ pipenv install
$ pipenv shell
$ python3 gitGraber.py
```

### MASSDNS

Enter to massdns directory and run:

```bash
$ cd /tools/recon/massdns
$ make
```