Install the ISCSI initiator tools
apt-get install open-iscsi

discover the iscsi luns:
iscsiadm --mode discovery --type sendtargets --portal 192.168.0.15

login in to the lun:
iscsiadm -m node -T iqn.1994-11.com.netgear:tnas-002:403d1035:group1 -p 192.168.0.15 --op update -l

set the ISCSI to auto login when the system start
iscsiadm -m node -T iqn.1994-11.com.netgear:tnas-002:403d1035:group1 -p 192.168.0.15 --op update -n node.startup -v automatic

check if the lun is available:
fdisk -l