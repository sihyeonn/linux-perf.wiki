Welcome to the linux-perf wiki!


# Environment
* OS : Linux mint 18.2 sonya Mate
* Kernel : 4.10.0-37-generic


# Process to contribute
## Setting Perf
1. Make your own repository in [here](https://github.com/new) to your account, and then make git clone your own repository.
e.g.
```
$ git clone https://github.com/sihyeonn/linux-perf.git
```

2. Add remote repository.
```
$ cd linux-perf
$ git remote add acme git://git.kernel.org/pub/scm/linux/kernel/git/acme/linux.git
```

3. Get the kernel sources and install perf.
```
$ git fetch acme perf/core
$ cd tools/perf
$ sudo apt-get install -y libdw-dev libelf-dev libnewt-dev libunwind8-dev elfutils libaudit-dev libperl-dev libnuma-dev binutils-dev flex bison libpython2.7-dev asciidoc liblzma-dev libiberty-dev libgtk2.0-dev libssl-dev
$ sudo make 
$ sudo make install
```
Or if you want to trace perf with [uftrace](https://github.com/namhyung/uftrace), you can use '-pg' options.
```
$ git fetch acme perf/core
$ cd tools/perf
$ sudo apt-get install -y libdw-dev libelf-dev libnewt-dev libunwind8-dev elfutils libaudit-dev libperl-dev libnuma-dev binutils-dev flex bison libpython2.7-dev asciidoc liblzma-dev libiberty-dev libgtk2.0-dev libssl-dev
$ sudo make EXTRA_CFLAGS='-pg'
$ sudo make install EXTRA_CFLAGS='-pg'
```

## Setting Git email
1. Install git-email
```
$ sudo apt-get install git-email
```

2. Set your informations.
e.g.
```
$ git config --global user.name "Sihyeon Jang"
$ git config --global user.email uneedsihyeon@gmail.com
$ git config --global sendemail.smtpserver smtp.gmail.com
$ git config --global sendemail.smtpserverport 587
$ git config --global sendemail.smtpuser uneedsihyeon@gmail.com
$ git config --global sendemail.smtpencryption tls
```

3. Change your account access for git-email in [here](https://support.google.com/accounts/answer/6010255?hl=en).

## Do you work!
When you work for contribution, you'd better use git tools. ```$ git show```, ```$ git log```, ```$ git blame```, ```$ git diff```, etc.

## Send patch files
1. git add something you want to commit.

2. git commit with message.
e.g.
```
$ git commit -m "perf top: Document missing options
>
>Cc: Jiri Olsa <jolsa@kernel.org>
>Cc: Namhyung Kim <namhyung@kernel.org>
>Signed-off-by: Sihyeon Jang <uneedsihyeon@gmail.com>"
```

3. Make a patch file.
```
$ git format-patch -1
```

4. Send a patch email. e.g.
```
$ git send-email --to "Arnaldo Carvalho de Melo <acme@kernel.org>" \
--cc "linux-kernel@vger.kernel.org" \
--cc "Jiri Olsa <jolsa@kernel.org>" \
--cc "Namhyung Kim <namhyung@kernel.org>" \
<filename of patch>.patch
```
