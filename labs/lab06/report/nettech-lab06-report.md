---
## Front matter
title: "Отчёт по лабораторной работе №6"
subtitle: "Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу RIP"
author: "Акунаева Антонина Эрдниевна"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---


# Цель работы

Изучение принципов маршрутизации по протоколу RIP в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования. [@TUIS-lab]

# Задание

**6.3.1. Настройка динамической маршрутизации в сетях IPv4 и IPv6**

Задана сеть (рис. 6.1), адреса сегментов сети (табл. 6.1), адреса, назначаемые интерфейсам устройств (табл. 6.2). Требуется настроить динамическую маршрутизацию по протоколу RIP.  

*Документирование моделируемой сети.*  

1. Продублируйте в отчёте таблицы адресации (табл. 6.1, табл. 6.2).  

2. В любом графическом редакторе (например, DIA) схематично изобразите моделируемую сеть. Разработайте схемы L1 и L3, ориентируясь на данные из таблиц адресации. Схемы добавьте в отчёт.  

**6.3.2. Задание для самостоятельного выполнения**  

1. Задокументировать моделируемую сеть: схемы L1, L3, заполнить таблицы адресации;  

2. Настроить двойной стек IPv4 и IPv6, проверить соединения;  

3. Настроить динамическую маршрутизацию сетей IPv4 и IPv6 для протокола RIP, проверить соединения и маршруты.  

# Выполнение лабораторной работы

**6.3.1. Настройка динамической маршрутизации в сетях IPv4 и IPv6**

**Таблица 6.1**  

*Таблица адресов сетей*  

| Устройства | Сеть | IPv4 | Сеть | IPv6|
|-----------|-------|---------------|---------------|
|PC1 | gw-01 | 10.0.10.0/24 | 2001:10::/64
|PC2 | gw-03 | 10.0.11.0/24 | 2001:11::/64
|gw-01 | gw-02 | 10.0.1.0/24 | 2001:1::/64
|gw-02 | gw-03 | 10.0.2.0/24 | 2001:2::/64
|gw-03 | gw-04 | 10.0.3.0/24 | 2001:3::/64
|gw-04 | gw-01 | 10.0.4.0/24 | 2001:4::/64

-----------

**Таблица 6.2**  

*Таблица адресации*  

| Устройство | Интерфейс | Адрес IP/префикс | Шлюз по умолчанию | Следующее устройство |
|------------|-----------|------------------|----------|------------------|
|gw-01 |eth0 |10.0.10.1/24 |n/a |PC1|
|gw-01 |eth0 |2001:10::1/64| n/a| PC1|
|gw-01 |eth1 |10.0.1.1/24| n/a |gw-02|
|gw-01 |eth1| 2001:1::1/64 |n/a |gw-02|
|gw-01 |eth2| 10.0.4.2/24 |n/a |gw-04|
|gw-01 |eth2 |2001:4::2/64| n/a |gw-04|
|gw-02 |eth0 |10.0.1.2/24 |n/a |gw-01|
|gw-02 |eth0 |2001:1::2/64| n/a |gw-01|
|gw-02 |eth1| 10.0.2.1/24| n/a |gw-03|
|gw-02 |eth1| 2001:2::1/64| n/a| gw-03|
|gw-03 |eth0| 10.0.11.1/24| n/a| PC2|
|gw-03 |eth0| 2001:11::1/64| n/a| PC2|
|gw-03 |eth1| 10.0.2.2/24 |n/a |gw-02|
|gw-03 |eth1| 2001:2::2/64| n/a |gw-02|
|gw-03 |eth2 |10.0.3.1/24| n/a |gw-04|
|gw-03 |eth2 |2001:3::1/64| n/a |gw-04|
|gw-04 |eth0 |10.0.3.2/24 |n/a |gw-03|
|gw-04 |eth0|2001:3::2/64| n/a |gw-03|
|gw-04 |eth1| 10.0.4.1/24 |n/a |gw-01|
|gw-04 |eth1 |2001:4::1/64 |n/a |gw-01|
|PC1 |NIC |10.0.10.10/24 |10.0.10.1 |gw-01|
|PC1 |NIC| 2001:10::a/64 |n/a |gw-01|
|PC2 |NIC |10.0.11.10/24 |10.0.11.1 |gw-03|
|PC2 |NIC |2001:11::a/64| n/a| gw-03|

В DIA составим схемы топологий L1 и L3 ([рис. @fig:001]-[рис. @fig:002]):

![Физическая топология L1](image/l1-1.PNG){#fig:001 width=70%}

![Логическая топология L3](image/l3-1.PNG){#fig:002 width=70%}

**Топология моделируемой сети**

Запустим GNS3 VM и GNS3. Создадим новый проект pr-gns3-rip и построим схему, использовав подходящие наименования и подключения. Включим захват травфика между маршрутизаторами и коммутаторами ([рис. @fig:003]):

![Топология](image/1.PNG){#fig:003 width=70%}

Присвоим оконечным устройствам PC1 и PC2 IPv4-адреса ([рис. @fig:004]):

PC1:

```
ip 10.0.10.10/24 10.0.10.1
save
show ip
```

PC2:

```
ip 10.0.11.10/24 10.0.11.1
save
show ip
```

![Присвоение IPv4-адресов устройствам](image/2.PNG){#fig:004 width=70%}

Настроим IPv4-адреса на интерфейсах маршрутизаторов, открыв их консоли ([рис. @fig:005]-[рис. @fig:006]):

*msk-aeakunaeva-gw-01:*

```
configure terminal
hostname msk-aeakunaeva-gw-01
interface eth0
ip address 10.0.10.1/24
no shutdown
exit
interface eth1
ip address 10.0.1.1/24
no shutdown
exit
interface eth2
ip address 10.0.4.2/24
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-02:*

```
configure terminal
hostname msk-aeakunaeva-gw-02
interface eth0
ip address 10.0.1.2/24
no shutdown
exit
interface eth1
ip address 10.0.2.1/24
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-03:*

```
configure terminal
hostname msk-aeakunaeva-gw-03
interface eth0
ip address 10.0.11.1/24
no shutdown
exit
interface eth1
ip address 10.0.2.2/24
no shutdown
exit
interface eth2
ip address 10.0.3.1/24
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-04:*

```
configure terminal
hostname msk-aeakunaeva-gw-04
interface eth0
ip address 10.0.3.2/24
no shutdown
exit
nterface eth1
ip address 10.0.4.1/24
no shutdown
exit
exit
write memory
show running-config
```

![Настройка IPv4-адресов маршрутизаторов](image/3.PNG){#fig:005 width=70%}

![Настройка IPv4-адресов маршрутизаторов](image/4.PNG){#fig:006 width=70%}

Присвоим оконечным устройствам PC1 и PC2 IPv6-адреса ([рис. @fig:007]):

PC1:

```
ip 2001:10::a/64
save
show ipv6
```

PC2:

```
ip 2001:11::a/64
save
show ipv6
```
 
![Присвоение IPv6-адресов устройствам](image/5.PNG){#fig:007 width=70%}

Настроим IPv6-адреса на интерфейсах маршрутизаторов ([рис. @fig:008]-[рис. @fig:009]):

*msk-aeakunaeva-gw-01:*

```
configure terminal
ipv6 forwarding
interface eth0
ipv6 address 2001:10::1/64
no ipv6 nd suppress-ra
ipv6 nd prefix 2001:10::/64
no shutdown
exit
interface eth1
ipv6 address 2001:1::1/64
no shutdown
exit
interface eth2
ipv6 address 2001:4::2/64
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-02:*

```
configure terminal
ipv6 forwarding
interface eth0
ipv6 address 2001:1::2/64
no shutdown
exit
interface eth1
ipv6 address 2001:2::1/64
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-03:*

```
configure terminal
ipv6 forwarding
interface eth0
ipv6 address 2001:11::1/64
no ipv6 nd suppress-ra
ipv6 nd prefix 2001:11::/64
no shutdown
exit
interface eth1
ipv6 address 2001:2::2/64
no shutdown
exit
interface eth2
ipv6 address 2001:3::1/64
no shutdown
exit
exit
write memory
show running-config
```

*msk-aeakunaeva-gw-04:*

```
configure terminal
ipv6 forwarding
interface eth0
ipv6 address 2001:3::2/64
no shutdown
exit
interface eth1
pv6 address 2001:4::1/64
no shutdown
exit
exit
write memory
show running-config
```

![Настройка IPv6-адресов маршрутизаторов](image/6.PNG){#fig:008 width=70%}

![Настройка IPv6-адресов маршрутизаторов](image/7.PNG){#fig:009 width=70%}

**Настройка динамической маршрутизации по протоколу RIP**

Настроим на маршрутизаторах RIP в качестве протокола динамической маршрутизации ([рис. @fig:010]):

*msk-aeakunaeva-gw-01:*

```
configure terminal
router rip
version 2
network eth0
network eth1
network eth2
exit
exit
write memory
```

*msk-aeakunaeva-gw-02:*

```
configure terminal
router rip
fig-router)# version 2
network eth0
network eth1
exit
exit
write memory
```

*msk-aeakunaeva-gw-03:*
configure terminal
router rip
version 2
network eth0
network eth1
network eth2
exit
exit
write memory
```

*msk-aeakunaeva-gw-04:*

```
configure terminal
router rip
version 2
network eth0
network eth1
exit
exit
write memory
```

![Настройка RIP протокола маршрутизаторов](image/8.PNG){#fig:010 width=70%}

Убедимся, что маршрутизация по RIP настроена ([рис. @fig:011]-[рис. @fig:012]):

```
ip route rip
ip rip
ip rip status
```

![Проверка настройки RIP на маршрутизаторах](image/9.PNG){#fig:011 width=70%}

![Проверка настройки RIP на маршрутизаторах](image/10.PNG){#fig:012 width=70%}

Проверим пути прохождения пакетов, пропинговав PC2 с PC1 и отследим путь следования пакетов, также проверим метрики протокола RIP ([рис. @fig:013]):

```
ping 10.0.11.10
trace 10.0.11.10 -P 6
``

```
show ip rip
```

![Проверка пути прохождения пакетов](image/11.PNG){#fig:013 width=70%}

Отключим на маршрутизаторе msk-aeakunaeva-gw-02 интерфейс eth0 и проверим после метрики протокола RIP на первом маршрутизаторе msk-aeakunaeva-gw-01, пропингуем с PC1 PC2. Пакеты не будут передоваться, но через примерно 2-3 минуты маршрут будет восстановлен ([рис. @fig:014]):

*msk-aeakunaeva-gw-02*

```
configure terminal
interface eth0
shutdown
exit
exit
write memory
```

*msk-aeakunaeva-gw-01*

```
show ip route rip
show ip rip status
show ip rip
```

![Отключение интерфейса](image/12.PNG){#fig:014 width=70%}

Включим на маршрутизаторе msk-aeakunaeva-gw-02 интерфейс и снова пропингуем PC2 с PC1 - пакеты проходят. Посмотрим захваченный на соединениях трафик в Wireshark ([рис. @fig:015]-[рис. @fig:016]):

*msk-aeakunaeva-gw-02*

```
configure terminal
interface eth0
no shutdown
exit
exit
write memory
```

В окне Wireshark видны пакеты ICMP эхо-запросов и ответов, которые генерируются при выполнении команды ping между узлами 10.0.10.10 и 10.0.11.10. Для трассировки маршрута используются TCP-пакеты с флагом SYN, а также видны их повторные отправки при отсутствии ответа. Протокол ARP используется для разрешения MAC-адресов в локальной сети (запрос «Who has 10.0.11.10?»). Кроме того, в захвате присутствуют пакеты протокола RIPv2, которые маршрутизаторы периодически отправляют на multicast-адрес 224.0.0.9 для обмена таблицами маршрутизации. Также видно ICMP-сообщение «Time-to-live exceeded», которое возвращается при трассировке, когда счетчик TTL пакета достигает нуля на одном из промежуточных узлов.

![Восстановление интерфейса](image/13.PNG){#fig:015 width=70%}

![Трафик Wireshark](image/14.PNG){#fig:016 width=70%}

Теперь настроим на маршрутизаторах RIPng для сетей IPv6. Для PC1 про пингуем PC2 и определим путь следования пакетов. На msk-aeakunaeva-gw-01 проверим метки протокола RIPng ([рис. @fig:017]):

*msk-aeakunaeva-gw-01:*

```
configure terminal
router ripng
network eth0
network eth1
network eth2
exit
exit
write memory
```

*msk-aeakunaeva-gw-02:*

```
configure terminal
router ripng
network eth0
network eth1
exit
exit
write memory
```

*msk-aeakunaeva-gw-03:*

```
configure terminal
router ripng
network eth0
network eth1
network eth2
exit
exit
write memory
```

*msk-aeakunaeva-gw-04:*

```
configure terminal
router ripng
network eth0
network eth1
exit
exit
write memory
```

*PC1:*

```
ping 2001:11::a
trace 2001:11::a
```

*msk-aeakunaeva-gw-01:*

```
show ipv6 ripng
```

![Настройка RIPng протокола маршрутизаторов](image/15.PNG){#fig:017 width=70%}

Отключим на маршрутизаторе msk-aeakunaeva-gw-02 интерфейс eth0, проверим метрики протокола RIPng у msk-aeakunaeva-gw-01 и после пропингуем с PC1 PC2. Пакеты не будут передоваться, через время также не удалось восстановить маршрут ([рис. @fig:018]):

*msk-aeakunaeva-gw-02:*

```
configure terminal
interface eth0
shutdown
exit
exit
write memory
```

*msk-aeakunaeva-gw-01*

```
show ipv6 ripng
```

![Отключение интерфейса](image/16.PNG){#fig:018 width=70%}

Вернём работу интерфейса eth0 у маршрутизатора msk-aeakunaeva-gw-02 и снова пропингуем PC2 с PC1. Просмотрим трафик в Wireshark ([рис. @fig:019]):

*msk-aeakunaeva-gw-02:*

```
configure terminal
interface eth0
no shutdown
```

Пинг между узлами 2001:10::a и 2001:11::a осуществляется с помощью пакетов ICMPv6 Echo. Трассировка маршрута в IPv6 использует UDP-пакеты, на которые промежуточные маршрутизаторы отвечают сообщениями ICMPv6 «Time Exceeded (Hop limit exceeded in transit)» при превышении лимита хопов, а конечный узел отвечает «Destination Unreachable (Port unreachable)». Для обмена маршрутной информацией в IPv6 применяется протокол RIPng, который рассылает обновления (Command Response, Version 1) на multicast-адрес FF02::9. Поскольку сеть использует двойной стек, в этом же захвате параллельно видны пакеты RIPv2 (адрес 224.0.0.9), которые продолжают обслуживать IPv4-маршрутизацию.

![Восстановление интерфейса и трафик Wireshark](image/17.PNG){#fig:019 width=70%}

**6.3.2. Задание для самостоятельного выполнения**

В новом проекте GNS3 построим новую схему сети ([рис. @fig:020]):

![Топология](image/18.PNG){#fig:020 width=70%}

**Таблица 6.3**  

*Таблица адресов сетей*  

| Устройства | Сеть IPv4 | Сеть IPv6 |
|------------|---------------|---------------------|
|PC1–gw-01 | 10.10.1.96/27 | 2001:db8:1:1::/64|
|PC2–gw-02 | 10.10.1.64/28 | 2001:db8:1:6::/64|
|gw-01–gw-03 | 10.10.1.4/30 | 2001:db8:1:2::/64|
|gw-02–gw-04 | 10.10.1.8/30 | 2001:db8:1:3::/64|
|gw-03–gw-02 | 10.10.1.16/30 | 2001:db8:1:4::/64|
|gw-04–gw-02 | 10.10.1.32/30 | 2001:db8:1:5::/64|

--------------

*Таблица адресации*  

| Устройство | Интерфейс | Адрес IP/префикс | Шлюз по умолчанию | Следующее устройство |
|------------|-----------|------------------|----------|------------------|
|gw-01 |eth0 | 10.10.1.96/27 | n/a |PC1|
|gw-01 |eth0 | 2001:DB8:1:1::/64 | n/a| PC1|
|gw-01 |eth1 | 10.10.1.4/30| n/a |gw-03|
|gw-01 |eth1 | 2001:DB8:1:2::/64 |n/a |gw-03|
|gw-01 |eth2 | 10.10.1.8/30 | n/a |gw-04|
|gw-01 |eth2 | 2001:DB8:1:3::/64 | n/a |gw-04|
|gw-03 |eth0 | 10.10.1.4/30 | n/a |gw-01|
|gw-03 |eth0 | 2001:DB8:1:2::/64 | n/a |gw-01|
|gw-03 |eth1 | 10.10.1.16/30 | n/a |gw-02|
|gw-03 |eth1 | 2001:DB8:1:4::/64 | n/a | gw-02|
|gw-02 |eth0 | 10.10.1.64/28 | n/a| PC2|
|gw-02 |eth0 | 2001:DB8:1:6::/64 | n/a| PC2|
|gw-02 |eth1 | 10.10.1.16/30 | n/a |gw-03|
|gw-02 |eth1 | 2001:DB8:1:4::/64 | n/a |gw-03|
|gw-02 |eth2 | 10.10.1.64/30 | n/a |gw-04|
|gw-02 |eth2 | 2001:DB8:1:5::/64 | n/a |gw-04|
|gw-04 |eth0 | 10.10.1.64/30 | n/a |gw-02|
|gw-04 |eth0 | 2001:DB8:1:5::/64 | n/a |gw-02|
|gw-04 |eth1 | 10.10.1.8/30 | n/a |gw-01|
|gw-04 |eth1 | 2001:DB8:1:3::/64 | n/a |gw-01|
|PC1 | NIC | 10.10.1.96/27 | 10.0.10.1 |gw-01|
|PC1 | NIC | 2001:DB8:1:1::/64 | n/a | gw-01|
|PC2 | NIC | 10.10.1.64/28 | 10.0.11.1 | gw-02|
|PC2 | NIC | 2001:DB8:1:6::/64 | n/a| gw-02|

В DIA составим схемы топологий L1 и L3 ([рис. @fig:021]-[рис. @fig:022]):

![Физическая топология L1](image/l1-2.PNG){#fig:021 width=70%}

![Логическая топология L3](image/l3-2.PNG){#fig:022 width=70%}

Произведём настройку оконечных устройств PC1 и PC2 по адресациям IPv4 и IPv6 ([рис. @fig:023]):

![Присвоение IPv4/IPv6-адресов устройствам](image/19.PNG){#fig:023 width=70%}

Далее настроим маршрутизаторы по адресам IPv4 ([рис. @fig:024]-[рис. @fig:025]):

![Настройка IPv4-адресов маршрутизаторов](image/20.PNG){#fig:024 width=70%}

![Настройка IPv4-адресов маршрутизаторов](image/21.PNG){#fig:025 width=70%}

Теперь настроим маршрутизаторы по адресам IPv6 ([рис. @fig:026]-[рис. @fig:027]):

![Настройка IPv6-адресов маршрутизаторов](image/22.PNG){#fig:026 width=70%}

![Настройка IPv6-адресов маршрутизаторов](image/23.PNG){#fig:027 width=70%}

Настроим динамическую маршрутизацию сетей IPv4 и IPv6 через протоколы RIP и RIPng соответственно для маршрутизаторов msk-aeakunaeva-gw-01/2/3/4 ([рис. @fig:028]):

![Настройка RIP/RIPng протоколов маршрутизаторов](image/24.PNG){#fig:028 width=70%}

Проверим подключение на маршрутизаторе msk-aeakunaeva-gw-01 и пропингуем устройство PC2 с PC1 - пакеты будут успешно проходить по обоим адресам IPv4 и IPv6 ([рис. @fig:029]):

![Проверка соединения](image/25.PNG){#fig:029 width=70%}


# Выводы

Я изучила принципы маршрутизации по протоколу RIP в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.

# Список литературы{.unnumbered} 

::: {#refs}
:::
