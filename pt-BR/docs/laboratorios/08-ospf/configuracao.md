# Lab 08 — Transcrição de configuração

[English](../../../../docs/labs/08-ospf/configuration.md) · [Anotações do laboratório](README.md) · [DOCX original](../../../../resources/08-ospf/configuration.docx)

## Switch 1 (Santarém)

```text
Switch(config)#vlan 10
Switch(config-vlan)#name SANTAREM
Switch(config-vlan)#EXIT
Switch(config)#interface giga
Switch(config)#interface gigabitEthernet 0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
Switch(config)#interface fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10
Switch(config-if)#exit
Switch(config)#
```

## Roteador 1 (Santarém)

```text
Router>
Router>
Router>
Router>
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface gig0/0
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
Router(config-if)#exit
Router(config)#interface gig0/0.10
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up
Router(config-subif)#
Router(config-subif)#
Router(config-subif)#encapsulation dot1Q 10
Router(config-subif)#ip address 192.168.10.1 255.255.255.0
Router(config-subif)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 10.0.12.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
Router(config-if)#exit
Router(config)#interface gig0/2
Router(config-if)#ip address 10.0.14.2 255.255.255.252
Router(config-if)#exit
Router(config)#interface gig0/2
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up
Router(config-if)#exit
Router(config)#ip dhcp ex
Router(config)#ip dhcp excluded-address 192.168.10.1
Router(config)#ip dhcp pool POOL_SANTAREM
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.1.1
Router(dhcp-config)#exit
Router(config)#
```

## Switch 2 (Belém)

```text
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#vlan 20
Switch(config-vlan)#name BELEM
Switch(config-vlan)#exit
Switch(config)#interface gig0/0
%Invalid interface type and number
Switch(config)#interface gig0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
Switch(config)#interface fa0/1
Switch(config-if)#switch
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 20
Switch(config-if)#exit
Switch(config)#
```

## Roteador 2 (Belém)

```text
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface gig0/0
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
Router(config-if)#
Router(config-if)#exit
Router(config)#interface gig0/0.20
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up
Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 192.168.20.1 255.255.255.0
Router(config-subif)#exit
Router(config)#ip dhcp exclu
Router(config)#ip dhcp excluded-address 192.168.20.1
Router(config)#ip dhcp pool POOL_BELEM
Router(dhcp-config)#network 192.168.20.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.20.1
Router(dhcp-config)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 10.0.12.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
%IP-4-DUPADDR: Duplicate address 10.0.12.1 on GigabitEthernet0/1, sourced by 0001.9728.5A02
%IP-4-DUPADDR: Duplicate address 10.0.12.1 on GigabitEthernet0/1, sourced by 0001.9728.5A02
Router(config-if)#no ip address 10.0.12.1 255.255.255.252
Router(config-if)#ip address 10.0.12.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface gig0/2
Router(config-if)#ip address 10.0.23.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up
```

## Switch 3 (Altamira)

```text
Switch>
Switch>
Switch>
Switch>
Switch>ENABLE
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#interface gig0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
Switch(config)#interface fa0/1
Switch(config-if)#exit
Switch(config)#vlan 30
Switch(config-vlan)#name ALTAMIRA
Switch(config-vlan)#exit
Switch(config)#interface fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 30
Switch(config-if)#exit
Switch(config)#
```

## Roteador 3 (Altamira)

```text
Router>
Router>
Router>
Router>
Router>
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#iinterface gig0/0
            ^
% Invalid input detected at '^' marker.
Router(config)#interface gig0/0
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
Router(config-if)#exit
Router(config)#interface gig0/0.30
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up
Router(config-subif)#encapsulation dot1Q 30
Router(config-subif)#ip address 192.168.30.1 255.255.255.0
Router(config-subif)#exit
Router(config)#ip dhcp ex
Router(config)#ip dhcp excluded-address 192.168.30.1
Router(config)#ip dhcp pool POOL_ALTAMIRA
Router(dhcp-config)#network 192.168.30.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.30.1
Router(dhcp-config)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 10.0.23.2
% Incomplete command.
Router(config-if)#ip address 10.0.23.2 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
Router(config-if)#exit
Router(config)#interface gig0/2
Router(config-if)#ip address 10.0.34.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up
Router(config-if)#exit
Router(config)#
```

## Switch 4 (Marabá)

```text
Switch>enable
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#vlan 40
Switch(config-vlan)#name MARABA
Switch(config-vlan)#exit
Switch(config)#interface gig0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#interface fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 40
Switch(config-if)#exit
Switch(config)#
```

## Roteador 4 (Marabá)

```text
Router>
Router>
Router>ENABLE
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface gig0/0
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
Router(config-if)#
Router(config-if)#exit
Router(config)#interface gig0/0.40
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to up
Router(config-subif)#
Router(config-subif)#encapsulation dot1Q 40
Router(config-subif)#ip address 192.168.40.1 255.255.255.0
Router(config-subif)#exit
Router(config)#ip dhcp ex
Router(config)#ip dhcp excluded-address 192.168.40.1
Router(config)#ip dhcp pool POOL_MARABA
Router(dhcp-config)#network 192.168.40.1 255.255.255.0
Router(dhcp-config)#no network 192.168.40.1 255.255.255.0
Router(dhcp-config)#network 192.168.40.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.40.1
Router(dhcp-config)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 10.0.34.2 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
Router(config-if)#exit
Router(config)#interface gig0/2
Router(config-if)#ip address 10.0.14.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/2, changed state to up
exit
Router(config)#
```

## Roteador 1

```text
Router>enable
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:33    10.0.12.2
GigabitEthernet0/1
4.4.4.4           1   FULL/BDR        00:00:32    10.0.14.1
GigabitEthernet0/2
Router#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
   D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area

   N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2

   E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP

   i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area

   \* - candidate default, U - per-user static route, o - ODR

   P - periodic downloaded static route
Gateway of last resort is not set
 10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.12.0/30 is directly connected, GigabitEthernet0/1
L       10.0.12.1/32 is directly connected, GigabitEthernet0/1
C       10.0.14.0/30 is directly connected, GigabitEthernet0/2
L       10.0.14.2/32 is directly connected, GigabitEthernet0/2
O       10.0.23.0/30 [110/2] via 10.0.12.2, 00:03:29, GigabitEthernet0/1
O       10.0.34.0/30 [110/2] via 10.0.14.1, 00:01:17, GigabitEthernet0/2
 192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0.10
O    192.168.20.0/24 [110/2] via 10.0.12.2, 00:05:55, GigabitEthernet0/1
O    192.168.30.0/24 [110/3] via 10.0.12.2, 00:01:17, GigabitEthernet0/1
                 \[110/3] via 10.0.14.1, 00:01:17, GigabitEthernet0/2
O    192.168.40.0/24 [110/2] via 10.0.14.1, 00:01:17, GigabitEthernet0/2
```

## Roteador 2

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:36    10.0.12.1
GigabitEthernet0/1
3.3.3.3           1   FULL/BDR        00:00:35    10.0.23.2
GigabitEthernet0/2
Router#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
   D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area

   N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2

   E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP

   i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area

   \* - candidate default, U - per-user static route, o - ODR

   P - periodic downloaded static route
Gateway of last resort is not set
 10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.12.0/30 is directly connected, GigabitEthernet0/1
L       10.0.12.2/32 is directly connected, GigabitEthernet0/1
O       10.0.14.0/30 [110/2] via 10.0.12.1, 00:02:31, GigabitEthernet0/1
C       10.0.23.0/30 is directly connected, GigabitEthernet0/2
L       10.0.23.1/32 is directly connected, GigabitEthernet0/2
O       10.0.34.0/30 [110/2] via 10.0.23.2, 00:02:31, GigabitEthernet0/2
O    192.168.10.0/24 [110/2] via 10.0.12.1, 00:07:04, GigabitEthernet0/1
 192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
L       192.168.20.1/32 is directly connected, GigabitEthernet0/0.20
O    192.168.30.0/24 [110/2] via 10.0.23.2, 00:04:48, GigabitEthernet0/2
O    192.168.40.0/24 [110/3] via 10.0.12.1, 00:02:31, GigabitEthernet0/1
                 \[110/3] via 10.0.23.2, 00:02:31, GigabitEthernet0/2
Router#
Router#
```

## Roteador 3

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:38    10.0.23.1
GigabitEthernet0/1
4.4.4.4           1   FULL/BDR        00:00:39    10.0.34.2
GigabitEthernet0/2
Router#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
   D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area

   N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2

   E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP

   i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area

   \* - candidate default, U - per-user static route, o - ODR

   P - periodic downloaded static route
Gateway of last resort is not set
 10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
O       10.0.12.0/30 [110/2] via 10.0.23.1, 00:06:04, GigabitEthernet0/1
O       10.0.14.0/30 [110/2] via 10.0.34.2, 00:03:46, GigabitEthernet0/2
C       10.0.23.0/30 is directly connected, GigabitEthernet0/1
L       10.0.23.2/32 is directly connected, GigabitEthernet0/1
C       10.0.34.0/30 is directly connected, GigabitEthernet0/2
L       10.0.34.1/32 is directly connected, GigabitEthernet0/2
O    192.168.10.0/24 [110/3] via 10.0.23.1, 00:03:46, GigabitEthernet0/1
                 \[110/3] via 10.0.34.2, 00:03:46, GigabitEthernet0/2
O    192.168.20.0/24 [110/2] via 10.0.23.1, 00:06:04, GigabitEthernet0/1
 192.168.30.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.30.0/24 is directly connected, GigabitEthernet0/0.30
L       192.168.30.1/32 is directly connected, GigabitEthernet0/0.30
O    192.168.40.0/24 [110/2] via 10.0.34.2, 00:03:56, GigabitEthernet0/2
Router#
```

## Roteador 4

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:34    10.0.34.1
GigabitEthernet0/1
1.1.1.1           1   FULL/DR         00:00:30    10.0.14.2
GigabitEthernet0/2
Router#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
   D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area

   N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2

   E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP

   i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area

   \* - candidate default, U - per-user static route, o - ODR

   P - periodic downloaded static route
Gateway of last resort is not set
 10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
O       10.0.12.0/30 [110/2] via 10.0.14.2, 00:04:46, GigabitEthernet0/2
C       10.0.14.0/30 is directly connected, GigabitEthernet0/2
L       10.0.14.1/32 is directly connected, GigabitEthernet0/2
O       10.0.23.0/30 [110/2] via 10.0.34.1, 00:04:56, GigabitEthernet0/1
C       10.0.34.0/30 is directly connected, GigabitEthernet0/1
L       10.0.34.2/32 is directly connected, GigabitEthernet0/1
O    192.168.10.0/24 [110/2] via 10.0.14.2, 00:04:46, GigabitEthernet0/2
O    192.168.20.0/24 [110/3] via 10.0.34.1, 00:04:46, GigabitEthernet0/1
                 \[110/3] via 10.0.14.2, 00:04:46, GigabitEthernet0/2
O    192.168.30.0/24 [110/2] via 10.0.34.1, 00:04:56, GigabitEthernet0/1
 192.168.40.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.40.0/24 is directly connected, GigabitEthernet0/0.40
L       192.168.40.1/32 is directly connected, GigabitEthernet0/0.40
Router#
```
