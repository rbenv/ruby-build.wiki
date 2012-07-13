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
