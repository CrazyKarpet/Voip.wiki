![image](https://github.com/CrazyKarpet/Voip/assets/70370923/be107c1c-2102-444a-acfb-9b81efd1d6d0)

## config

```
#switch0
en
conf t

no ip domain-lookup

vlan 2
 name blackhole
vlan 5
 name Native
vlan 10 
 name DATA
vlan 20
 name VOICE


interface range fa0/1-24,Gi0/1-2
 switchport mode access
 switchport nonegotiate
 switchport access vlan 2
 shutdown


interface fa0/1
 switchport access vlan 10
 switchport voice vlan 20
 no shutdown

interface fa0/2
 switchport access vlan 10
 switchport voice vlan 20
 no shutdown

interface fa0/3
 switchport access vlan 10
 switchport voice vlan 20
 no shutdown


interface g0/1
 NO switchport access vlan 2
 no shutdown
 description CONNECTION TO ROUTER-ON-A-STICK CME ROUTER
 switchport mode trunk
 SWITCHPORT TRUNK ALLOWED VLAN 5,10,20
 switchport trunk native vlan 5

exit
exit
wr



##################################################################
#Router0

en
conf t

no ip domain-lookup


interface fa0/0
 no ip address
 no shut
 exit
interface fa0/0.10
 description ROUTER INTERFACE FOR DATA VLAN
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface fa0/0.20
 description ROUTER INTERFACE FOR VOICE VLAN
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.20.5
 exit


ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
ip dhcp pool DATA_SCOPE
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 4.2.2.2
 exit
ip dhcp pool VOICE_SCOPE
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 option 150 ip 192.168.20.1
 dns-server 4.2.2.2
 exit


telephony-service
 max-ephones ?
 max-ephones 24
 max-dn ?
 max-dn 48
 exit
 
telephony-service
 ip source-address 192.168.20.1 port 2000
 create cnf-files
 exit

ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
ephone-dn 3
 number 1003
 exit

telephony-service
 auto assign 1 to 5

exit
exit
wr

```