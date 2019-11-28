On 32bit linux

    git clone https://github.com/royhills/arp-scan.git
    cd arp-scan
    autoreconf --install
    export CPPFLAGS='-I/usr/local/include'
    export LDFLAGS='-L/usr/local/lib'
    ./configure -host=arm-linux
    make
    arm-linux-strip arp-scan
