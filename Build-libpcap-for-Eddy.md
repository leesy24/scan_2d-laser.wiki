On 32bit linux

    sudo apt-get install flex bison byacc
    mkdir libpcap;cd libpcap
    wget http://www.tcpdump.org/release/libpcap-1.8.1.tar.gz
    tar xvf libpcap-1.8.1.tar.gz
    cd libpcap-1.8.1/
    export PATH=/opt/lemonix/cdt/bin:$PATH
    export CC=arm-linux-gcc
    ./configure -host=arm-linux -with-pcap=linux
    make
    su
    export PATH=/opt/lemonix/cdt/bin:$PATH
    make install
