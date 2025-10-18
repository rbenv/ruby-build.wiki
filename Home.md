ruby-build is a tool that downloads and compiles various versions of Ruby. It is
exposed as `rbenv install` through [rbenv][] or simply as `ruby-build` when
used standalone.

* [Updating ruby-build](#updating-ruby-build)
* [Troubleshooting](#troubleshooting)
* Writing [[custom build definitions|Definitions]]

## Suggested build environment

ruby-build will try its best to download and compile the wanted Ruby version,
but sometimes compilation fails because of unmet system dependencies, or
compilation succeeds but the new Ruby version exhibits weird failures at
runtime. The following instructions are our recommendations for a reasonable
build environment.

### macOS

We recommend using [Homebrew][] to manage installing packages on macOS.

```sh
# install Xcode Command Line Tools
xcode-select --install
# install dependencies with Homebrew
brew install openssl@3 readline libyaml gmp autoconf
```

> [!NOTE]
> It is no longer necessary to set RUBY_CONFIGURE_OPTS to explicitly link to Homebrew OpenSSL, since ruby-build will now automatically detect and link to a compatible OpenSSL version.

**Ruby 3.0** or older versions need OpenSSL 1.1 instead of OpenSSL 3. (Note that these Ruby versions are now unsupported upstream and might experience other build failures depending on OS and CPU architecture combinations.)
```sh
# only for Ruby 3.0, 2.7, or older
brew install rbenv/tap/openssl@1.1
```

**Ruby 3.2** and above requires the Rust compiler if you want to have [YJIT][] enabled:
```sh
brew install rust
ruby-build 3.2.2 /opt/rubies/ruby-3.2.2 -- --enable-yjit
```

### Ubuntu/Debian/Mint

Minimum requirement of the latest stable version

```sh
apt-get install build-essential autoconf libssl-dev libyaml-dev zlib1g-dev libffi-dev libgmp-dev rustc
```

The old stable versions are also required the following packages

```sh
apt-get install patch libreadline6-dev libncurses5-dev libgdbm6 libgdbm-dev libdb-dev
```

Depending on your OS version, `libgdbm6` won't be available. In that case, try an earlier version, such as `libgdbm5`.

### RHEL/CentOS

RHEL 8:

```sh
yum install -y autoconf gcc patch bzip2 openssl-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tar
```

RHEL 9:

```sh
dnf install -y autoconf gcc patch bzip2 openssl-devel libffi-devel readline zlib-devel gdbm ncurses-devel tar perl-FindBin
```

> [!NOTE]
> If Ruby compilation fails with error related to its "psych" extension, try additionally installing the "libyaml" library with development headers. The `libyaml-devel` package might not be available from default repositories, but there are [instructions on how to additionally enable it](https://github.com/rbenv/ruby-build/issues/2437).

For **Rocky Linux 9**, the following is needed in addition to the _RHEL 9_ instructions above:
```sh
dnf --enablerepo=crb install libyaml-devel
```

If you want Ruby to compile with [YJIT][], you need to use RHEL 8+ and install the Rust compiler:

```sh
yum install -y rust
```

### Fedora

```sh
dnf install -y autoconf gcc rust patch make bzip2 openssl-devel libyaml-devel libffi-devel readline-devel gdbm-devel ncurses-devel perl-FindBin
```

#### Fedora >= v40

Fedora 40+ switches the zlib library from zlib-devel to [zlib-ng-compat-devel](https://packages.fedoraproject.org/pkgs/zlib-ng/zlib-ng-compat-devel/)

[More info](https://github.com/rvm/rvm/issues/5478) on rvm's issue tracker.

```sh
dnf install -y zlib-ng-compat-devel
```

#### Fedora <= v39

```sh
dnf install -y zlib-devel
```

### FreeBSD

```sh
pkg install devel/autoconf devel/bison devel/patch lang/gcc lang/rust databases/gdbm devel/gmake devel/libffi textproc/libyaml devel/ncurses security/openssl devel/readline
```

### openSUSE

```sh
zypper install -y gcc make rust patch automake bzip2 libopenssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel
```

### Solus

```sh
eopkg it autoconf gmp-devel libffi-devel rust openssl-devel yaml-devel zlib-ng-devel -c system.devel
```

### Arch Linux

```sh
pacman -S --needed base-devel rust libffi libyaml openssl zlib
```

If needed, install [gcc6](https://aur.archlinux.org/packages/gcc6) from the AUR.

### Alpine Linux

```sh
apk add build-base gcc6 patch bzip2 libffi-dev openssl-dev ncurses-dev gdbm-dev zlib-dev readline-dev yaml-dev
```

If you plan to use [YJIT][], the `rust` package will also be required

```sh
apk add rust
```

## Updating ruby-build

If you have trouble installing a Ruby version, first try to update ruby-build to
get the latest bug fixes and Ruby definitions.

First locate it on your system:

```sh
which ruby-build
ls "$(rbenv root)"/plugins
```

If it's in `/opt/homebrew/bin` or `/usr/local/bin` on a Mac, you've probably installed it via
[Homebrew][]:

```
brew upgrade ruby-build
```

Or, if you have it installed via git as an rbenv plugin:

```sh
git -C "$(rbenv root)"/plugins/ruby-build pull
```

## Troubleshooting

For more troubleshooting tips, check [the Discussions section](https://github.com/rbenv/ruby-build/discussions).

### bigdecimal error

Compiling Ruby 3.0 on macOS 14+ will fail due to a known bug in bigdecimal:

```
bigdecimal.c:303:5: error: 'maybe_unused' attribute cannot be applied to types
```

The solution is to apply an [upstream patch](https://github.com/ruby/ruby/commit/1dfe75b0beb7171b8154ff0856d5149be0207724) from Ruby 3.1:

```
brew install rbenv/tap/openssl@1.1
curl -fsSL https://github.com/ruby/ruby/commit/1dfe75b0beb7171b8154ff0856d5149be0207724.patch | rbenv install 3.0.7 --patch
```

### Missing OpenSSL

    The Ruby openssl extension was not compiled. Missing the OpenSSL lib?

You may need to install openssl development headers:

* Ubuntu: `apt-get install libssl-dev`
* Fedora: `yum install openssl-devel`
* Void Linux: `xbps-install -Su openssl-devel`
* Homebrew: `brew install openssl@3`

> [!NOTE]
> Keep in mind that ruby-build tries to detect an OpenSSL version already installed on the system and, failing that, it automatically downloads and installs a version of OpenSSL exclusively for use with Ruby. Therefore, the fact that a system OpenSSL version is missing should _not_ be a blocker for installing Ruby with ruby-build. The `Missing the OpenSSL lib?` error message, however, might be an indicator that something else went wrong when trying to link to an existing OpenSSL version.

If installing these extra packages did not help, something else might have caused Ruby's `openssl` extension to fail while compiling, but often there will not be any further information in ruby-build's log about this.

To look into the build log for the `openssl` extension specifically, take a note of the build directory named in `Inspect or clean up the working tree at <DIR>` of ruby-build's output, then find the `ruby-*/ext/openssl/mkmf.log` file there.

If you have multiple OpenSSL versions installed on the system, it might help to pick one explicitly:
```sh
ruby-build <version> <destination> -- --with-openssl-dir="$(brew --prefix openssl@3)"
```

### Ruby on Apple Silicon

Compiling Ruby on Apple's ARM-based CPU architectures (called "M1", "M2", etc. in Apple's marketing and `arm64` in ruby-build) used to be tricky and failure-prone shortly after those CPUs just launched, but those issues are now largely resolved in upstream software and building Ruby 2.6 and newer on those systems should not need any special workarounds.

The most common cause of compilation errors (typically indicated by a failure in the "readline" extension) is having migrated from an older, Intel-based Mac to Apple Silicon, which also migrated a previous Homebrew installation under the `/usr/local` prefix.

A migrated Homebrew install still largely works on the new machine; however, it will contain binaries and libraries compiled for the old `amd64` architecture instead of the native `arm64`, and when Ruby tries to use those libraries when compiling, it often fails with cryptic errors when building extensions such as "readline".

To check your Homebrew installation, run `brew config`:
1. HOMEBREW_PREFIX should be `/opt/homebrew` on Apple Silicon and _not_ `/usr/local`;
2. You should see `Rosetta 2: false`, which means that Homebrew is running natively and not under an emulated CPU architecture using Apple's Rosetta software. If the value is `true`, you should search your shell configuration files for tricks such as `arch -x86_64 brew` and _remove that_, as using CPU translation should not be necessary for Homebrew.

Finally, if you're migrating Homebrew from `/usr/local` or have stopped using the `arch -x86_64 brew` trick, you should _reinstall all Homebrew formulae_ to make sure they're all compiled for native CPU architecture.

To reinstall Homebrew:
1. Run `brew bundle dump` to generate a Brewfile;
2. (Optional) Run `less Brewfile` to inspect the list of formulae and other Homebrew software;
3. [Uninstall Homebrew](https://github.com/Homebrew/install?tab=readme-ov-file#uninstall-homebrew) from `/usr/local`:
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/uninstall.sh)" -- --path=/usr/local
   ```
4. Install Homebrew to `/opt/homebrew`:
   ```sh
   NONINTERACTIVE=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
5. Run `/opt/homebrew/bin/brew bundle install` to reinstall everything listed in the Brewfile.

### "RuntimeError: missing -arch"

This error can happen if JRuby was found in PATH and selected as a "base ruby" when building a new Ruby version.

Perhaps counter-intuitively, the Ruby build system can use another pre-existing Ruby that is already on the system; it calls that a "base ruby" or "BASERUBY". However, when the "base ruby" is itself unsuitable, like JRuby seems to be, that can halt the installation of a new Ruby version with a cryptic RuntimeError.

One solution is to use configure flags to explicitly point the build system to a working Ruby version on the system:
```sh
ruby-build 3.4.7 /path/to/ruby -- --with-baseruby=/usr/bin/ruby
```

Another solution, if using rbenv, is to ensure the "global" Ruby version isn't JRuby:
```sh
rbenv global 3.4.7
```

If you don't have any versions of Ruby installed other than JRuby, another option that works just fine is

```sh
rbenv install 3.4.7 -- --without-baseruby
```

### GNU binutils

Compiling Ruby will fail with cryptic errors on macOS systems where GNU `binutils` was installed via Homebrew and linked into PATH:

    ld: archive member '/' not a mach-o file in '.../libruby.3.4-static.a'

The offending utilities are `ar` and `ranlib` which, when shadowing system `/usr/bin/ar` or `/usr/bin/ranlib`, cause problems in compiling Ruby.

The solution is to unlink binutils (`brew unlink binutils`) or otherwise remove them from PATH if they were placed there manually.

### `C compiler cannot create executables`

There can be different causes of this error and none of them are usually immediately apparent. However, often the cause is that the build environment is incomplete or broken. Make sure you first follow the instructions in [Suggested build environment](#suggested-build-environment).

### Anaconda

Having the Anaconda set of Python tools on the system is [known to cause issues](https://github.com/rbenv/ruby-build/issues/1364) with building Ruby, often resulting in compilation errors mentioning the `nm` utility:

```
error: nm: invalid argument --
Usage: nm [-agnopruUmxjlfAPL[s segname sectname] [-] [-t format] [[-arch <arch_flag>] ...] [file ...]
Undefined symbols for architecture arm64:
...
```

This is because the Anaconda distribution adds its own set of command-line utilities to PATH, `nm` included, and that shadows the system utility of the same name. (The "Miniconda" distribution does not do the same and seems to be safe for Ruby for the time being.)

The temporary solution is to deactivate Anaconda in the current shell, removing its utilities from PATH:
```
$ conda deactivate
```

The permanent solution would be to modify Anaconda behavior to [prevent it from auto-activating](https://docs.conda.io/projects/conda/en/stable/dev-guide/deep-dives/activation.html) in every new shell instance, or to uninstall Anaconda completely.

### Fedora 42 and Ruby 3.1

Fedora 42 users have reported problems with compiling Ruby 3.1 (and older) or installing gems with native extensions. One failure reported has this stack trace:

```
enc/jis/props.kwd:146:1: error: conflicting types for ‘onig_jis_property’; have ‘const struct enc_property *(const char *, size_t)’ {aka ‘const struct enc_property *(const char *, long unsigned int)’}
enc/jis/props.kwd:40:35: note: previous declaration of ‘onig_jis_property’ with type ‘const struct enc_property *(void)’
   40 | static const struct enc_property *onig_jis_property(/*!ANSI{*/const char *str, unsigned int len/*}!ANSI*/);
      |                                   ^~~~~~~~~~~~~~~~~
make[1]: *** [enc.mk:645: enc/euc_jp.o] Error 1
```

The problem, it seems, stems from GCC version in Fedora 42 being gcc v15, which has updated [the default mode from gnu17 to gnu23](https://gcc.gnu.org/gcc-15/changes.html#c). Ruby 3.1 and older does not compile in the "gnu23" mode, so the solution is to use compiler flags to downgrade the mode to "gnu17":

```
RUBY_CFLAGS="-std=gnu17" rbenv install 3.1.7
```

The same workaround should also apply to Aurora, Bazzite, BlueFin, and uCore systems.

For Ruby 2.7 & 3.0, the workaround also requires a C++ compiler for some reason (Ruby source files are C, not C++).

```
sudo rpm-ostree install gcc-c++
systemctl reboot
RUBY_CFLAGS="-std=gnu17" rbenv install 3.0.7
```

### `mkdir: /Volumes/Macintosh: Not a directory`

This can occur if you have [more than one disk drive][disks] and your home
directory is physically mounted on a volume that might have a space in its name,
such as `Macintosh HD`:

```
$ df
/dev/disk2    ...  /
/dev/disk1s2  ...  /Volumes/Macintosh HD
```

The easiest solution is to avoid building a Ruby version to any path that has
space characters in it. So instead of building into
`~/.rbenv/versions/<version>`, which is the default for `rbenv install
<version>`, instead you could install into `/opt/rubies/<version>` and symlink
`/opt/rubies` as `~/.rbenv/versions` so rbenv continues to work as before.

[disks]: https://github.com/sstephenson/ruby-build/issues/748#issuecomment-95143238

### Arch Linux default gem install path

    WARNING:  You don't have ${HOME}/.gem/ruby/1.8/bin in your PATH,
              gem executables will not run.

The system Ruby creates the `/etc/gemrc` file which contains `--user-install` by
default so that `pacman`-managed gems are not mixed up with externally installed
gems. This setting affects the `gem` command in all Ruby versions, so all gems
will get installed under `~/.gem` instead of the default install path
`$(rbenv prefix)/lib/ruby/gems`.

This is not a problem for ruby-build, but rbenv doesn't play well with
`--user-install`, since it can't discover gem executables that were placed under
`~/.gem`.

### No space left on device

Some distributions will mount a tmpfs partition with low disk space to `/tmp`,
such as 250 MB. You can check this with:

    mount | grep tmp
    df -h | grep tmp

Compiling Ruby requires at least 265 MB, so you should temporarily resize `/tmp`
to allow more usage:

    rm -rf /tmp/ruby-build*
    mount -o remount,size=300M,noatime /tmp

### `Cannot load such file -- auto_gem`

Gentoo defines a system-wide `RUBYOPT` environment variable that automatically
wants to load `auto_gem` whenever any Ruby scripts gets executed. This will fail
for Ruby versions other than the system one.

```
$ cat /etc/env.d/10rubygems
RUBYOPT="-rauto_gem"
```

The solution is to configure your shell init script to `export -n RUBYOPT`
(unexport) the value from your environment.

### `gcc: internal compiler error: Killed`

Machines that report a large amount of CPU cores but not enough RAM might
experience this error when compiling.

Use `MAKE_OPTS` to lower the number of parallel processes:

```sh
MAKE_OPTS=-j2 ruby-build ...
```


 [Homebrew]: http://brew.sh/
 [rbenv]: https://github.com/rbenv/rbenv#readme
 [YJIT]: https://github.com/ruby/ruby/blob/master/doc/yjit/yjit.md