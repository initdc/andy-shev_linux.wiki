```
sudo sed -i "s/# deb-src/deb-src/g" /etc/apt/sources.list
sudo apt update
sudo apt build-dep -y linux

make x86_64_defconfig
make deb-pkg
make tar-pkg
```