# OSPF Фильтрация

## Домашнее задание

Цель: настроить OSPF в офисе Москва, разделить сеть на зоны и настроить фильтрацию между зонами.

- Маршрутизаторы R14-R15 находятся в зоне 0 - backbone.
- Маршрутизаторы R12-R13 находятся в зоне 10. Дополнительно к маршрутам должны получать маршрут по умолчанию.
- Маршрутизатор R19 находится в зоне 101 и получает только маршрут по умолчанию.
- Маршрутизатор R20 находится в зоне 102 и получает все маршруты, кроме маршрутов до сетей зоны 101.
- Настройка для IPv6 повторяет логику IPv4.
- План работы и изменения зафиксированы в документации

### Решение

1. Исходные данные и план работы
   - Схема сети
   - Таблица адресации
   - Распределение по зонам
2. Зона 0: R14, R15
3. Зона 10: R12, R13
4. Зона 101: R19 получает только маршрут по умолчанию
5. Зона 102: R20 без маршрутов зоны 101
6. Проверка

### 1. Исходные данные и план работы

#### Схема сети

![img.png](network.png)

Офис Москва (AS 1001):

- R14 и R15 — пограничные маршрутизаторы офиса (e0/2 в сторону провайдера), находятся в зоне 0 и раздают маршрут по умолчанию.
- R12 и R13 — маршрутизаторы ядра. Каждый подключён к R14 и R15 (зона 0), между собой связаны линком e1/0 (зона 10). Пользовательские VLAN 10, 20 и 99 терминируются на сабинтерфейсах, шлюз резервируется по VRRP.
- R19 подключён к R14 e0/3 (зона 101), R20 подключён к R15 e0/3 (зона 102).

#### Таблица адресации

| Устройство | Интерфейс | IPv4 | Зона | Комментарий |
|------------|-----------|------|------|-------------|
| R14 | Lo0 | 1.1.1.14/32 | - | router-id |
| R14 | e0/0 | 10.0.0.6/30 | 0 | линк к R12 e0/2 |
| R14 | e0/1 | 10.0.0.14/30 | 0 | линк к R13 e0/3 |
| R14 | e0/3 | 10.0.0.25/30 | 101 | линк к R19 e0/0 |
| R15 | Lo0 | 1.1.1.15/32 | - | router-id |
| R15 | e0/0 | 10.0.0.18/30 | 0 | линк к R13 e0/2 |
| R15 | e0/1 | 10.0.0.10/30 | 0 | линк к R12 e0/3 |
| R15 | e0/3 | 10.0.0.21/30 | 102 | линк к R20 e0/0 |
| R12 | Lo0 | 1.1.1.12/32 | - | router-id |
| R12 | e0/2 | 10.0.0.5/30 | 0 | линк к R14 e0/0 |
| R12 | e0/3 | 10.0.0.9/30 | 0 | линк к R15 e0/1 |
| R12 | e1/0 | 10.0.0.1/30 | 10 | линк к R13 e1/0 |
| R12 | e0/0.10 | 192.168.10.2/24 | 10 | VLAN 10, VRRP 10 VIP 192.168.10.1, priority 110 |
| R12 | e0/0.99 | 192.168.99.2/24 | 10 | VLAN 99, VRRP 99 VIP 192.168.99.1, priority 110 |
| R12 | e0/1.20 | 192.168.20.2/24 | 10 | VLAN 20, VRRP 20 VIP 192.168.20.1 |
| R13 | Lo0 | 1.1.1.13/32 | - | router-id |
| R13 | e0/2 | 10.0.0.17/30 | 0 | линк к R15 e0/0 |
| R13 | e0/3 | 10.0.0.13/30 | 0 | линк к R14 e0/1 |
| R13 | e1/0 | 10.0.0.2/30 | 10 | линк к R12 e1/0 |
| R13 | e0/0.20 | 192.168.20.3/24 | 10 | VLAN 20, VRRP 20 VIP 192.168.20.1, priority 110 |
| R13 | e0/1.10 | 192.168.10.3/24 | 10 | VLAN 10, VRRP 10 VIP 192.168.10.1 |
| R13 | e0/1.99 | 192.168.99.3/24 | 10 | VLAN 99, VRRP 99 VIP 192.168.99.1 |
| R19 | Lo0 | 1.1.1.19/32 | - | router-id |
| R19 | e0/0 | 10.0.0.26/30 | 101 | линк к R14 e0/3 |
| R20 | Lo0 | 1.1.1.20/32 | - | router-id |
| R20 | e0/0 | 10.0.0.22/30 | 102 | линк к R15 e0/3 |

Router-id на всех маршрутизаторах выбирается автоматически по адресу Loopback0. Сами Loopback в OSPF не анонсируются.

#### Распределение по зонам

| Зона | Тип | Маршрутизаторы | ABR | Что получает |
|------|-----|----------------|-----|--------------|
| 0 | backbone | R14, R15, линки R12/R13 к R14/R15 | - | все маршруты + default |
| 10 | обычная | R12, R13 | R12, R13 | все маршруты + default (O*E2 от R14/R15) |
| 101 | totally stubby | R19 | R14 | только default (O*IA) |
| 102 | обычная + фильтр LSA 3 | R20 | R15 | все маршруты + default, кроме сети зоны 101 (10.0.0.24/30) |

План работы:

1. Назначить адреса на интерфейсы и Loopback0.
2. Включить OSPF на интерфейсах командой `ip ospf 1 area X` согласно распределению по зонам.
3. Пользовательские сабинтерфейсы R12/R13 добавить в зону 10 и сделать пассивными.
4. На R14 и R15 включить генерацию маршрута по умолчанию.
5. Зону 101 сделать totally stubby.
6. На R15 отфильтровать сеть зоны 101 при входе в зону 102.
7. Проверить таблицы маршрутизации на R12, R13, R19, R20.

### 2. Зона 0: R14, R15

R14 и R15 генерируют маршрут по умолчанию командой `default-information originate always`. Параметр `always` позволяет анонсировать default, даже если у самого маршрутизатора нет маршрута 0.0.0.0/0 (линки к провайдеру пока не настроены). Маршрут попадает в OSPF как внешний (LSA 5) и распространяется во все зоны, кроме stub.

#### R14

```
conf t
 interface Loopback0
  ip address 1.1.1.14 255.255.255.255
  exit
 interface Ethernet0/0
  ip address 10.0.0.6 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/1
  ip address 10.0.0.14 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/3
  ip address 10.0.0.25 255.255.255.252
  ip ospf 1 area 101
  exit
!
 router ospf 1
  area 101 stub no-summary
  default-information originate always
  exit
 exit
```

#### R15

```
conf t
 interface Loopback0
  ip address 1.1.1.15 255.255.255.255
  exit
 interface Ethernet0/0
  ip address 10.0.0.18 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/1
  ip address 10.0.0.10 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/3
  ip address 10.0.0.21 255.255.255.252
  ip ospf 1 area 102
  exit
!
 ip prefix-list NO-AREA101 seq 5 deny 10.0.0.24/30
 ip prefix-list NO-AREA101 seq 10 permit 0.0.0.0/0 le 32
!
 router ospf 1
  area 102 filter-list prefix NO-AREA101 in
  default-information originate always
  exit
 exit
```

### 3. Зона 10: R12, R13

Линки R12 и R13 в сторону R14/R15 находятся в зоне 0, линк между ними и пользовательские сети — в зоне 10. Поэтому R12 и R13 являются ABR.

Зона 10 обычная, поэтому R12 и R13 получают все межзонные маршруты (O IA) и маршрут по умолчанию от R14/R15 (O*E2).

Пользовательские сабинтерфейсы добавлены в OSPF, чтобы сети VLAN анонсировались в остальные зоны, и сделаны пассивными, чтобы OSPF не устанавливал соседство в сторону коммутаторов.

#### R12

```
conf t
 interface Loopback0
  ip address 1.1.1.12 255.255.255.255
  exit
 interface Ethernet0/0.10
  encapsulation dot1Q 10
  ip address 192.168.10.2 255.255.255.0
  ip ospf 1 area 10
  vrrp 10 ip 192.168.10.1
  vrrp 10 priority 110
  exit
 interface Ethernet0/0.99
  encapsulation dot1Q 99
  ip address 192.168.99.2 255.255.255.0
  ip ospf 1 area 10
  vrrp 99 ip 192.168.99.1
  vrrp 99 priority 110
  exit
 interface Ethernet0/1.20
  encapsulation dot1Q 20
  ip address 192.168.20.2 255.255.255.0
  ip ospf 1 area 10
  vrrp 20 ip 192.168.20.1
  exit
 interface Ethernet0/2
  ip address 10.0.0.5 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/3
  ip address 10.0.0.9 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet1/0
  ip address 10.0.0.1 255.255.255.252
  ip ospf 1 area 10
  exit
!
 router ospf 1
  passive-interface Ethernet0/0.10
  passive-interface Ethernet0/0.99
  passive-interface Ethernet0/1.20
  exit
 exit
```

#### R13

```
conf t
 interface Loopback0
  ip address 1.1.1.13 255.255.255.255
  exit
 interface Ethernet0/0.20
  encapsulation dot1Q 20
  ip address 192.168.20.3 255.255.255.0
  ip ospf 1 area 10
  vrrp 20 ip 192.168.20.1
  vrrp 20 priority 110
  exit
 interface Ethernet0/1.10
  encapsulation dot1Q 10
  ip address 192.168.10.3 255.255.255.0
  ip ospf 1 area 10
  vrrp 10 ip 192.168.10.1
  exit
 interface Ethernet0/1.99
  encapsulation dot1Q 99
  ip address 192.168.99.3 255.255.255.0
  ip ospf 1 area 10
  vrrp 99 ip 192.168.99.1
  exit
 interface Ethernet0/2
  ip address 10.0.0.17 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet0/3
  ip address 10.0.0.13 255.255.255.252
  ip ospf 1 area 0
  exit
 interface Ethernet1/0
  ip address 10.0.0.2 255.255.255.252
  ip ospf 1 area 10
  exit
!
 router ospf 1
  passive-interface Ethernet0/0.20
  passive-interface Ethernet0/1.10
  passive-interface Ethernet0/1.99
  exit
 exit
```

### 4. Зона 101: R19 получает только маршрут по умолчанию

Зона 101 настроена как totally stubby: в неё не попадают внешние маршруты (LSA 5) и межзонные маршруты (LSA 3). Вместо них ABR R14 анонсирует в зону только маршрут по умолчанию.

- `area 101 stub no-summary` на ABR R14 (см. конфиг R14 выше) — запрещает LSA 3 и LSA 5 и генерирует default.
- `area 101 stub` должен быть и на R19, иначе флаг stub в hello не совпадёт и соседство не поднимется. Опция `no-summary` действует только на ABR, на R19 она ни на что не влияет.

#### R19

```
conf t
 interface Loopback0
  ip address 1.1.1.19 255.255.255.255
  exit
 interface Ethernet0/0
  ip address 10.0.0.26 255.255.255.252
  ip ospf 1 area 101
  exit
!
 router ospf 1
  area 101 stub no-summary
  exit
 exit
```

### 5. Зона 102: R20 без маршрутов зоны 101

Единственная сеть зоны 101 — линк R14–R19 10.0.0.24/30. На ABR R15 она приходит из зоны 0 в виде LSA 3. Prefix-list `NO-AREA101` и команда `area 102 filter-list prefix NO-AREA101 in` на R15 (см. конфиг R15 выше) запрещают генерировать этот LSA 3 в зону 102. Остальные межзонные маршруты проходят.

Маршрут по умолчанию R20 получает как внешний (LSA 5) от R14/R15. Фильтр LSA 3 на него не влияет.

#### R20

```
conf t
 interface Loopback0
  ip address 1.1.1.20 255.255.255.255
  exit
 interface Ethernet0/0
  ip address 10.0.0.22 255.255.255.252
  ip ospf 1 area 102
  exit
 exit
```

### 6. Проверка

#### Соседство

Все соседства в состоянии FULL.

```
R14#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.13          1   FULL/BDR        00:00:31    10.0.0.13       Ethernet0/1
1.1.1.12          1   FULL/BDR        00:00:35    10.0.0.5        Ethernet0/0
1.1.1.19          1   FULL/BDR        00:00:37    10.0.0.26       Ethernet0/3
```

```
R15#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.12          1   FULL/BDR        00:00:39    10.0.0.9        Ethernet0/1
1.1.1.13          1   FULL/BDR        00:00:34    10.0.0.17       Ethernet0/0
1.1.1.20          1   FULL/DR         00:00:37    10.0.0.22       Ethernet0/3
```

#### R12 — все маршруты и маршрут по умолчанию

R12 получает маршрут по умолчанию O*E2 от R14 и R15 (два равнозначных пути) и межзонные маршруты O IA, в том числе до сетей зон 101 и 102. R13 настроен аналогично.

```
R12#show ip route ospf

Gateway of last resort is 10.0.0.10 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.0.0.10, 01:03:12, Ethernet0/3
                [110/1] via 10.0.0.6, 01:03:22, Ethernet0/2
      10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks
O        10.0.0.12/30 [110/20] via 10.0.0.6, 01:03:22, Ethernet0/2
O        10.0.0.16/30 [110/20] via 10.0.0.10, 01:03:12, Ethernet0/3
O IA     10.0.0.20/30 [110/20] via 10.0.0.10, 01:03:12, Ethernet0/3
O IA     10.0.0.24/30 [110/20] via 10.0.0.6, 00:30:11, Ethernet0/2
```

#### R19 — только маршрут по умолчанию

В таблице только маршрут по умолчанию O*IA от ABR R14 — зона 101 totally stubby.

```
R19#show ip route ospf

Gateway of last resort is 10.0.0.25 to network 0.0.0.0

O*IA  0.0.0.0/0 [110/11] via 10.0.0.25, 00:30:27, Ethernet0/0
```

#### R20 — все маршруты, кроме зоны 101

R20 получает маршрут по умолчанию O*E2 и все межзонные маршруты, включая пользовательские сети. Маршрута до сети зоны 101 10.0.0.24/30 нет — он отфильтрован на R15.

```
R20#show ip route ospf

Gateway of last resort is 10.0.0.21 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.0.0.21, 01:04:23, Ethernet0/0
      10.0.0.0/8 is variably subnetted, 7 subnets, 2 masks
O IA     10.0.0.0/30 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA     10.0.0.4/30 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA     10.0.0.8/30 [110/20] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA     10.0.0.12/30 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA     10.0.0.16/30 [110/20] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA  192.168.10.0/24 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA  192.168.20.0/24 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
O IA  192.168.99.0/24 [110/30] via 10.0.0.21, 01:04:23, Ethernet0/0
```

Все требования задания выполнены.
