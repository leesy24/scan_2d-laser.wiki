On Eddy

Add scan_2d-laser.sh with & on start script(ex. ttySerial.sh)

    #! /bin/sh
    
    ## This file:  /flash/ttySerial.sh
    ## 
    ## USE from :  /etc/init.d/S50ttySerial
    ##
    ## --------------------------------------------
    
    ip address add 10.0.0.223/16 dev eth0
    ## ---(USE for DPS2590 IP with 192.168.0.223)-- ##
    sleep 1

    /flash/scan_2d-laser.sh &

    while true; do
    ....

