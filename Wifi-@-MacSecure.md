

`sudo nano /etc/wpa_suppliment/wpa_supplicant.conf`

For information on setting up wpa_supplicant, see this link:  http://www.lsi.upc.edu/lclsi/Manuales/wireless/files/wpa_supplicant.conf


The following seems to work for MacSecure:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=CA 

network={
      ssid="MacSecure"
      scan_ssid=1
      key_mgmt=WPA-EAP
      pairwise=CCMP TKIP
      group=CCMP TKIP
      eap=PEAP
      identity="MacID"
      password="MacPassword"
      phase1="peapver=0"
      phase2="auth=MSCHAPV2"
}
```


`sudo nano /etc/network/interfaces`


```
auto lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0

iface wlan0 inet static
	address 172.17.34.234   	#If you wish to change this static IP address, only change the .234 to values between 1-254
	netmask 255.255.248.0		#This is native to MacSecure, do not change if you are connecting to McMaster's wifi
	gateway 130.113.255.255		#This is native to MacSecure, do not change if you are connecting to McMaster's wifi

        pre-up wpa_supplicant -B -Dwext -i wlan0 -c/etc/wpa_supplicant/wpa_supplicant.conf
        post-down killall -q wpa_supplicant


ifup wlan0
```

Activate wireless network
`sudo ifconfig wlan0 up`


Make sure changes get applied
`wpa_cli -i wlan0 reconfigure`


Check that wlan0 is up and get the IP address (inet addr)
`sudo ifconfig` 


