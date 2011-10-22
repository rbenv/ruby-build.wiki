## zlib
If you use gem for installing packages and you get

    ERROR:  Loading command: install (LoadError)
        cannot load such file -- zlib
    ERROR:  While executing gem ... (NameError)
        uninitialized constant Gem::Commands::InstallCommand

install zlib libraries **before** installing ruby with ruby-build. Or just install ruby again after installing zlib

Ubuntu:

`sudo apt-get install zlib1g-dev`