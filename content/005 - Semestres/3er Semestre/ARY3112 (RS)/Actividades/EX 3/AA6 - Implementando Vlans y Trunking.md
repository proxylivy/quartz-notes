# Info

# Desarrollo

```
## Revisar
sh running-config
sh int <()> switchport
sh vlan brief
sh vlan summary
sh int vlan <(number)>

----------------
## Esto va en los 3 switch

vlan 10
name Admin
exit
!
vlan 20
name Accounts
exit
!
vlan 30
name HR
exit
!
vlan 40
name Voice
exit
!
vlan 99
name Management
exit
!
vlan 100
name Native
exit

-------------
##SWA
int G0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10
switchport trunk allowed vlan 20
switchport trunk allowed vlan 30
switchport trunk allowed vlan 40
switchport trunk allowed vlan 99
switchport trunk allowed vlan 100
end
!
int G0/2
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10
switchport trunk allowed vlan 20
switchport trunk allowed vlan 30
switchport trunk allowed vlan 40
switchport trunk allowed vlan 99
switchport trunk allowed vlan 100
end
!
int G0/1
switchport mode trunk
switchport nonegotiate
exit
int G0/2
switchport mode trunk
switchport mode dynamic auto
exit
!
-----------------

## SWB

int fa0/1
switchport mode access
switchport access vlan 10
exit
!
int fa0/2
switchport mode access
switchport access vlan 20
exit
!
int fa0/3
switchport mode access
switchport access vlan 30
exit
!
int vlan 99
ip add 192.168.99.253 255.255.255.0
no shut
exit
!
int g0/1
switchport mode trunk
switchport trunk native vlan 99
switchport nonegotiate
exit

## SWC
int fa0/1
switchport mode access
switchport access vlan 10
exit
!
int fa0/2
switchport mode access
switchport access vlan 20
exit
!
int fa0/3
switchport mode access
switchport access vlan 30
exit
!
int vlan 99
ip a 192.168.99.252 255.255.255.0
no shut
exit
!
int vlan 99
ip a 192.168.99.253 255.255.255.0
no shut
exit
!
int vlan 99
ip a 192.168.99.254 255.255.255.0
no shut
exit
!
------------
enable
config t

int fa/01
end


mls qos trust cos
switchport voice vlan voice
```