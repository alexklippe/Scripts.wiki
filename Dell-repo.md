sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F9FDA6BED73CDC22
sudo pt-key export D73CDC22 | gpg --dearmour -o /usr/share/keyrings/dell.gpg

sudo add-apt-repository 'deb http://dell.archive.canonical.com/updates bionic-dell public'
sudo add-apt-repository 'deb [arch=amd64 signed-by=/usr/share/keyrings/dell.gpg] http://oem.archive.canonical.com/updates jammy-dell-jellyfish-minccino'

https://askubuntu.com/questions/1398344/apt-key-deprecation-warning-when-updating-system