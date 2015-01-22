Hey folks !

First of all, let me congratulate you, as you have been able to get here ! Don't know how, but i sincerely hope that you know what you are doing and what you are about to do in a short moment with the wonderful Coeos++ editor. You might eventually revolutionize the entire world. Just keep in mind that P.G. might disagree. So, now you're warned... and anyway all this is out of my responsibility.

J.Fellus 

# Installation

First create a new directory to put coeos++ sources into.
Then just type in a console (into this directory) :


    git clone https://github.com/jfellus/libgraphounet.git
    git clone https://github.com/jfellus/libboiboites.git
    git clone https://github.com/jfellus/coeos3.git

    cd libgraphounet
    make external_libs
    make -j4

    cd ../libboiboites
    make external_libs
    make -j4

    cd ../coeos3
    make external_libs
    make -j4
    sudo make install

That's it.
You might have to log out and log in to update the shortcuts that were automatically created in your GNOME environment menus. 

You can now click on the coeos++ icon (in GNOME, you'll find it in Applications/Programming/coeos++).

Enjoy !


**IMPORTANT : Don't hesitate to report any bug you discover ! This will greatly improve usability of the software, albeit dramatically decreasing the quality of my thesis manuscript**


# Eventual prerequisites

Eventually you'll have to install libmicrohttpd

    sudo apt-add-repository ppa:teward/libmicrohttpd-quantal
    sudo apt-get update
    sudo apt-get install libmicrohttpd10


On old linux distributions, you'll have to install GCC 4.8 and G++ 4.8 by typing :

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.8 g++-4.8

    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 0
    sudo update-alternatives --config gcc

    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 0
    sudo update-alternatives --config g++


