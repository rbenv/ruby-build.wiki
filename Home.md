## zlib
If you use gem for installing packages and you get

    ERROR:  Loading command: install (LoadError)
        cannot load such file -- zlib
    ERROR:  While executing gem ... (NameError)
        uninitialized constant Gem::Commands::InstallCommand

install zlib libraries **before** installing ruby with ruby-build. Or just install ruby again after installing zlib

Ubuntu:

`sudo apt-get install zlib1g-dev`

## Readline support

Install `libreadline-dev` first before running `ruby-build`

`sudo apt-get install libreadline-dev`

## Installing 1.8.7-p302 (and lower) on OS X 10.7+

Ruby 1.8.7 patchlevel 302 (and below) has a known compiler bug, however will complete the rbenv install process. This bug will cause a segmentation fault whenever a SSL connection is opened.

To fix this, pass in the following compiler flags to the [ruby-build] process:

    $ CFLAGS="-O2 -fno-tree-dce -fno-optimize-sibling-calls" rbenv install 1.8.7-p302

## Installing 1.9.3 on OS X 10.7+, with a working OpenSSL implementation

Ruby 1.9.3 does not seem to work well on OS X 10.7 and newer, and will cause a segmentation fault whenever an SSL connection is opened. To fix this you need to install a newer version of OpenSSL via either [Homebrew] or [MacPorts].

    $ brew install openssl

Once you have OpenSSL you need to know its path. [Homebrew] will warn you about having multiple copies on OS X being dangerous, and won't symlink it into `/usr/local`. But it will tell you a path like `/usr/local/Cellar/openssl/1.0.1c` which you need to know when building. If you forget, run `brew info openssl` to find out where it is. Then with [ruby-build] you can set the configure options and build a working version of Ruby.

    $ CONFIGURE_OPTS="--with-openssl-dir=/usr/local/Cellar/openssl/1.0.1c" rbenv install 1.9.3-p194

  [ruby-build]: https://github.com/sstephenson/ruby-build
  [Homebrew]: http://mxcl.github.com/homebrew/
  [MacPorts]: http://www.macports.org/

## Removing a ruby version

    rm -rf .rbenv/versions/1.9.3-p0

## Installing a 32 bit ruby on 64 bit OS

    CONFIGURE_OPTS="--with-arch=i386" CFLAGS="-arch i386" LDFLAGS="-arch i386" ruby-build options

## Installing a system-wide Ruby
If you want to install a Ruby interpreter that's available to all users and system scripts (no rbenv), use `/usr/local/` as the install path. For example:

    sudo ruby-build 1.9.3-p194 /usr/local/

## Make your rubies a little faster
You can set your CFLAGS to accepted safe values to help get a little more speed. I found this especially useful for REE on MacOSX.

    CFLAGS='-g -O2'

## Build failed - bad interpreter: Permission denied

If you encounter this error while installing ruby and your server is a VPS, the **/tmp** directory where ruby-build download and compile the packages is probably mounted as **noexec**. You can check with your hosting provider if wether they provide a way to bypass this protection.

If the answer is no, just set the **$TMPDIR** environment variable to wherever you have a write + execution rights. For example:

    export TMPDIR="$HOME/src"

Please note you'll have to do it every time you'll want to install a new version of ruby unless you write this command in your `~/.bashrc`.

## Build failed

If you've got something like that:

```
$ rbenv install 1.9.3-p194
Downloading http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz...
Installing yaml-0.1.4...

BUILD FAILED
```
please, be sure to have "make" installed (```$ sudo apt-get install make```). On Ubuntu Server, by default, it doesn't.

## It seems your ruby installation is missing psych (for YAML output)
(also see see https://github.com/sstephenson/ruby-build/issues/119 for background)
It seems your ruby installation is missing psych (for YAML output).
To eliminate this warning, please install libyaml and reinstall your ruby.

1. Make sure you have libyaml installed (on Gentoo "emerge libyaml")
2. the yaml that gets built by ruby-build seems to miss the libyaml libraries. Manually installing yaml and ruby can solve this (there may be simpler solutions)

### Install YAML
```
  cd /tmp
  wget http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz
  tar xzf yaml-0.1.4.tar.gz 
  cd yaml-0.1.4
  ./configure --prefix=/usr/local
  make && make install
  cd /tmp
```

### Install Ruby (replace with whatever ruby version you want)
```
  wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p194.tar.gz
  tar xzf ruby-1.9.3-p194.tar.gz 
  cd ruby-1.9.3-p194
  ./configure --prefix=/path/to/rbenv/versions/1.9.3-p194 --enable-shared --disable-install-doc --with-opt-dir=/usr/local/lib
  make && make install
  rbenv global 1.9.3-p194
```

This will put the ruby install where rbenv can find it.

## How to install Ruby with rbenv on Ubuntu 12.04

See: http://www.stehem.net/2012/05/08/how-to-install-ruby-with-rbenv-on-ubuntu-12-04.html