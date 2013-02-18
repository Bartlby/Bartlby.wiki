expect you have a freshly installed debian running :)


(debian-6.0.6-amd64-netinst.iso) - used for this document.



#get the DEBS
download the debian packages and put them to: `/root/RELEASE/BIN/`

#install
`cd /root/RELEASE/BIN/`

`dpkg -i *.deb` 

#RESOLVE DEPENCIES:
`apt-get install -f`
#fix ui permissions
`chmod -R a+rw /var/www/bartlby-ui/`

#surf to the UI
http://HOSTNAME/bartlby-ui/
