# Info

Objetivo: Resolver los ejercicios de configuración ubicados en la carpeta “Anexos”

## Configuracion

No recuerdo el contexto real de estos comandos
```
SWITCH 1
hostname S1
!
enable secret cisco
!
line console 0
pass cisco
login
exit
!
line vty 0 4
pass duoc
login
exit
!
vlan 99
name admin
exit
!
int vlan 99
ip add 10.10.10.2 255.255.255.0
no shut
exit
!
ip default-gateway 10.10.10.1
!
int gi0/1
switchport mode trunk

-----------------------------------------------

SWITCH 2
hostname S2
!
enable secret cisco
!
line console 0
pass cisco
login
exit
!
line vty 0 4
pass duoc
login
exit
!
vlan 99
name admin
exit
!
int vlan 99
ip add 10.10.30.2 255.255.255.0
no shut
exit
!
ip default-gateway 10.10.30.1
!
int gi0/1
switchport mode trunk

------------------------------------------------------------

router 1

hostname R1
!
int gi0/1
no ip add
no shut
exit
!
int gi0/1.99
encapsulation dot1q 99
ip add 10.10.10.1 255.255.255.0
no shut
exit
!
int gi0/0
ip add 10.10.20.1 255.255.255.0
no shut
exit
!
ip route 0.0.0.0 0.0.0.0 10.10.20.2

----------------------------------

R2
hostname R2
!
int gi0/1
ip add 10.10.30.1 255.255.255.0
no shut
exit
!
int gi0/0
ip add 10.10.20.2 255.255.255.0
no shut
exit
!
ip route 0.0.0.0 0.0.0.0 10.10.20.1
```