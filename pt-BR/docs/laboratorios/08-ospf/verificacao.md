# Lab 08 — Transcrição de verificação

[English](../../../../docs/labs/08-ospf/verification.md) · [Anotações do laboratório](README.md) · [DOCX original](../../../../resources/08-ospf/verification.docx)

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
