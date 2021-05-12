# Creating your own project

To use bootstrap.sh for building your own projects:

* copy *"bootstrap.sh"* and the *"bootstrap-plugins"* you need to your project directory. 
  If you use git, you can run:
```git submodule init
git submodule add https://github.com/heeplr/rpi-cookstrap bootstrap
ln -s bootstrap/bootstrap.sh .
ln -s bootstrap/bootstrap-plugins .
git add bootstrap.sh bootrstrap-plugins
git commit -m 'installed rpi-cookstrap'
```

* create a *["bootstrap-dist"](#dist-dir)* directory with
all the files you want to copy/append to your raspi.
* create a *[bootstrap.cfg](#config)*
* run ```./bootstrap.sh``` to build your image