ruby-build is a tool that downloads and compiles various versions of Ruby. It is
exposed as `rbenv install` through rbenv or simply as `ruby-build` when used
standalone.

* [Updating ruby-build](wiki#updating-ruby-build)
* [Troubleshooting](wiki#troubleshooting)

## Suggested build environment

ruby-build will try its best to download and compile the wanted Ruby version,
but sometimes compilation fails because of unmet system dependencies, or
compilation succeeds but the new Ruby version exhibits weird failures at
runtime. The following instructions are our recommendations for a sane build
environment.

* **Mac OS X:**

  If you haven't done so, install Xcode Command Line Tools
  (`xcode-select --install`) and [Homebrew][]. Then:

    ```sh
    # optional, but recommended:
    brew install openssl libyaml

    # required for building Ruby <= 1.9.3-p0:
    brew tap homebrew/dupes && brew install apple-gcc42
    ```

* **Ubuntu/Debian:**

    ```sh
    apt-get install build-essential autoconf libssl-dev libyaml-dev \
                    libreadline6 libreadline6-dev zlib1g zlib1g-dev
    ```

* **CentOS/Fedora:**

    ```sh
    yum install gcc-c++ openssl-devel readline readline-devel \
                zlib zlib-devel libyaml-devel
    ```

* **Arch Linux:**

    ```sh
    pacman -S gcc zlib readline autoconf make
    ```

## Updating ruby-build

If you have trouble installing a Ruby version, first try to update ruby-build to
get the latest bug fixes and Ruby definitions.

First locate it on your system:

```sh
which ruby-build
ls "$(rbenv root)"/plugins
```

If it's in `/usr/local/bin` on a Mac, you've probably installed it via
[Homebrew][]:

```
brew upgrade ruby-build
```

Or, if you have it installed via git as an rbenv plugin:

```sh
cd "$(rbenv root)"/plugins/ruby-build && git pull
```


## Troubleshooting

### Missing OpenSSL

    The Ruby openssl extension was not compiled. Missing the OpenSSL lib?

You probably need to install openssl development headers:

* Ubuntu: `apt-get install libssl-dev`
* Fedora: `yum install openssl-devel`

### Installing 2.0 on OS X 10.9 (Mavericks)

    fatal error: 'stdlib.h' file not found

You can try installing XCode Command Line tools to get GCC:

1. `xcode-select --install`
2. `rbenv install 2.0.0-p247`

### Installing 1.8.7 on OS X 10.8+ (Mountain Lion)

Recent versions of OS X have dropped GCC in favor of clang. This works fine for
Ruby 1.9+ but not for older Rubies. They've additionally removed X Windows by
default, which creates issues for the Tcl/Tk bindings.

1. Install [XQuartz](http://xquartz.macosforge.org/)
2. Install [Homebrew][]
3. `brew tap homebrew/dupes` (repository for duplicate system tools)
4. `brew install apple-gcc42`
5. `CPPFLAGS=-I/opt/X11/include rbenv install 1.8.7-p374`

### 1.8.7-p302 (and lower) segfaults for HTTPS requests on OS X 10.7+

Ruby 1.8.7 patchlevel 302 (and below) has a known compiler bug, however
compiling Ruby will finish without errors. The bug will cause a segmentation
fault whenever an SSL connection is opened.

Try setting the following flags and recompiling Ruby:

```sh
CFLAGS="-O2 -fno-tree-dce -fno-optimize-sibling-calls" rbenv install 1.8.7-p302
```

### Trouble with `irb` or `pry`

Try installing readline and recompiling Ruby.

* Ubuntu: `apt-get install libreadline-dev`
* Fedora: `yum install readline-devel`
* Mac OS X with [Homebrew][]:

    ```sh
    brew install readline
    RUBY_CONFIGURE_OPTS=--with-readline-dir="$(brew --prefix readline)" rbenv install 1.9.3-p286
    ```

### Missing zlib

    cannot load such file -- zlib

Try installing zlib and recompiling Ruby.

* Ubuntu: `apt-get install zlib1g-dev`
* Fedora: `yum install zlib-devel`

### Arch Linux default gem install path

    WARNING:  You don't have ${HOME}/.gem/ruby/1.8/bin in your PATH,
              gem executables will not run.

The system Ruby creates the `/etc/gemrc` file which contains `--user-install` by
default so that `pacman`-managed gems are not mixed up with externally installed
gems. This setting affects the `gem` command in all Ruby versions, so all gems
will get installed under `~/.gem` instead of the default install path
`$(rbenv prefix)/lib/ruby/gems`.

### Missing psych for YAML

    It seems your ruby installation is missing psych (for YAML output).

Try installing libyaml and recompiling Ruby.

See [#119](https://github.com/sstephenson/ruby-build/issues/119) for background.

### "Bad interpreter: Permission denied"

If you encounter this error while installing ruby and your server is a VPS, the
`/tmp` directory where ruby-build downloads and compiles the packages is probably
mounted as `noexec`. You can check with your hosting provider whether they
provide a way to bypass this protection.

If the answer is no, just set the `$TMPDIR` environment variable to wherever you
have a write & execution rights. For example:

```sh
TMPDIR="$HOME/src" rbenv install ...
```


  [Homebrew]: http://brew.sh/
