Sync Script


```bash
#!/bin/bash
cd /root
#dump local SHM
rm -vf 1.dmp.gz
rm -vf 1.dmp
/storage/SF.NET/BARTLBY/GIT/bartlby-core/bartlby_shmt dump /opt/bartlby 1.dmp

SI=$(stat -t 1.dmp|awk '{print $2}');
SI=$[SI+20];

#scp to remote
gzip 1.dmp
scp  -i /storage/SF.NET/BARTLBY/priv 1.dmp.gz root@januschka.com:/root/1.dmp.gz

#replay shm


ssh -i /storage/SF.NET/BARTLBY/priv  root@januschka.com -C "rm /root/1.dmp"
ssh -i /storage/SF.NET/BARTLBY/priv  root@januschka.com -C "cd /root;gunzip /root/1.dmp.gz"
ssh -i /storage/SF.NET/BARTLBY/priv  root@januschka.com -C " /storage/SF.NET/BARTLBY/GIT/bartlby-core/bartlby_shmt replay /opt/bartlby-second /root/1.dmp $SI"

rsync -av /opt/bartlby/ -e "ssh -i /storage/SF.NET/BARTLBY/priv" root@januschka.com:/opt/bartlby-second/

´´´