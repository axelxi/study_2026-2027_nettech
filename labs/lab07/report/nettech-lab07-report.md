---
## Front matter
title: "Отчёт по лабораторной работе №7"
subtitle: "Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу OSPF"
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

Изучение принципов маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования. [@TUIS-lab]

# Задание

1. Продублируйте в отчёте таблицы адресации (табл. 7.1, табл. 7.2).  

2. В любом графическом редакторе (например, DIA) схематично изобразите моделируемую сеть. Разработайте схемы L1 и L3, ориентируясь на данные из таблиц адресации. Схемы добавьте в отчёт.  

3. Настройте OSPFv2 и OSPFv3 на устройствах.  

4. Выполнить самостоятельное задание.  

# Выполнение лабораторной работы

**7.3.1. Настройка динамической маршрутизации в сетях IPv4 и IPv6**  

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

**Настройка динамической маршрутизации по протоколу OSPF**

Запустим GNS3 VM и GNS3. Откроем проект pr-gns3-rip из предыдущей лабораторной. Включим захват травфика между маршрутизаторами и коммутаторами и запустим все устройства. Т.к. первичную настройку устройств мы уже производили, перейдём сразу к настройке OSPF ([рис. @fig:003]):

![Топология сети](image/1.PNG){#fig:003 width=70%}

На маршрутизаторах msk-aeakunaeva-gw-0x настроим OSPFv2 для сетей IPv4, открыв консоли каждого из устройств ([рис. @fig:004]):
 
*msk-aeakunaeva-gw-01:*
 
```
configure terminal
router ospf
 network 10.0.10.0/24 area 0.0.0.0
 network 10.0.1.0/24 area 0.0.0.0
 network 10.0.4.0/24 area 0.0.0.0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-02:*
 
```
configure terminal
router ospf
 network 10.0.1.0/24 area 0.0.0.0
 network 10.0.2.0/24 area 0.0.0.0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-03:*
 
```
configure terminal
router ospf
 network 10.0.11.0/24 area 0.0.0.0
 network 10.0.2.0/24 area 0.0.0.0
 network 10.0.3.0/24 area 0.0.0.0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-04:*
 
```
configure terminal
router ospf
 network 10.0.3.0/24 area 0.0.0.0
 network 10.0.4.0/24 area 0.0.0.0
 exit
exit
write memory
```

![Настройка OSPFv2 для IPv4](image/2.PNG){#fig:004 width=70%}

На маршрутизаторе msk-aeakunaeva-gw-01 пвроерим таблицу маршрутизации протокола OSPFv2 ([рис. @fig:005]):
 
*msk-aeakunaeva-gw-01:*
 
```
show ip ospf neighbor
show ip ospf route
```

С консоли устройства PC1 пропингуем PC2 и определим путь следования пакетов:

*PC1:*
 
```
ping 10.0.11.10
trace 10.0.11.10 -P 6
```

![Проверка соединения](image/3.PNG){#fig:005 width=70%}

На маршрутизаторе msk-aeakunaeva-gw-02 отключим интерфейс eth0, после чего проверим таблицу маршрутизации на msk-aeakunaeva-gw-01 и снова пропингуем PC2 с PC1. Подключение восстановится быстро (около 1-2 минут) ([рис. @fig:006]):

*msk-aeakunaeva-gw-02:*
 
```
configure terminal
interface eth0
 shutdown
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-01:*
 
```
show ip ospf neighbor
show ip ospf route
```
 
*PC1:*
 
```
ping 10.0.11.10
trace 10.0.11.10 -P 6
```

Далее включим интерфейс eth0 на маршрутизаторе msk-aeakunaeva-gw-02 и снова пропингуем PC2 с PC1 (передача пакетов восстановится):

*msk-aeakunaeva-gw-02:*
 
```
configure terminal
interface eth0
 no shutdown
 exit
exit
write memory
```
 
*PC1:*
 
```
ping 10.0.11.10
trace 10.0.11.10 -P 6
```

![Отключение и включение интерфейса gw-02](image/4.PNG){#fig:006 width=70%}

Просмотрим захватываемый с подключения маршрутизаторов и коммутаторов Wireshark соединения и следование пакетов ([рис. @fig:007]):

Прoцecc уcтaновлeния ТCР-cоeдинeния мeжду ΡС1 (10.0.10.10) и PC2 (10.0.11.10) пpepывaeтся из-зa oтcутcтвия маршрутa или нeдocтупнοсти xοcтa,︋ что подтвepждaeтcя поcлeдующими пакетами IСMPv6 «Destination Unreachable». Пapaллельнo мapшpутизaтор gw-01 регуляpнo oтпpaвляет OSPF Ηellо-пaкеты нa мультикacт-адpec 224.︌0.︌0.︌5 для пoддержaния cоceдствa,⁢ а также гeнepирует RIPv2 Rеѕрonѕе,‪ что указывает нa вοзмoжнοe наличиe cмeшaннoй конфигурации пpοтοкoлοв или остaтков предыдущeй нacтpοйки.︂
 
![Захват трафика Wireshark для OSPFv2](image/5.PNG){#fig:007 width=70%}

Настроим OSPFv3 для сетей IPv6 на маршрутизаторах ([рис. @fig:008]):

*msk-aeakunaeva-gw-01:*
 
```
configure terminal
router ospf6
 ospf6 router-id 1.1.1.1
 exit
interface eth0
 ipv6 ospf6 area 0
 exit
interface eth1
 ipv6 ospf6 area 0
 exit
interface eth2
 ipv6 ospf6 area 0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-02:*
 
```
configure terminal
router ospf6
 ospf6 router-id 2.2.2.2
 exit
interface eth0
 ipv6 ospf6 area 0
 exit
interface eth1
 ipv6 ospf6 area 0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-03:*
 
```
configure terminal
router ospf6
 ospf6 router-id 3.3.3.3
 exit
interface eth0
 ipv6 ospf6 area 0
 exit
interface eth1
 ipv6 ospf6 area 0
 exit
interface eth2
 ipv6 ospf6 area 0
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-04:*
 
```
configure terminal
router ospf6
 ospf6 router-id 4.4.4.4
 exit
interface eth0
 ipv6 ospf6 area 0
 exit
interface eth1
 ipv6 ospf6 area 0
 exit
exit
write memory
```

![Настройка OSPFv3 для IPv6](image/6.PNG){#fig:008 width=70%}

Пропингуем PC2 с PC1, определим пути следования пакетов и проверим таблицу маршрутизации протокола OSPFv3 на msk-aeakunaeva-gw-01 ([рис. @fig:009]):
 
​​​​​​​*PC1:*
 
```
ping 2001:11::a
trace 2001:11::a
```

*msk-aeakunaeva-gw-01:*
 
```
show ipv6 ospf6 neighbor
show ipv6 ospf6 route
```

![Проверка соединения](image/7.PNG){#fig:009 width=70%}

На маршрутизаторе msk-aeakunaeva-gw-02 отключим интерфейс eth0, после чего проверим таблицу маршрутизации на msk-aeakunaeva-gw-01 и снова пропингуем PC2 с PC1. Подключение восстановится примерно через 5 минут ([рис. @fig:010]):

*​​​​​​​msk-aeakunaeva-gw-02:*
 
```
configure terminal
interface eth0
 shutdown
 exit
exit
write memory
```
 
*msk-aeakunaeva-gw-01:*
 
```
​​​​​​​show ipv6 ospf6 route
```​​​​​​​
 
​​​​​​​*PC1:*
 
```
ping 2001:11::a
trace 2001:11::a
```
 
​​​​​​​*msk-aeakunaeva-gw-02:*
 
```
configure terminal
interface eth0
 no shutdown
 exit
exit
write memory
```
 
*PC1:*
 
```
ping 2001:11::a
trace 2001:11::a
```

![Отключение и включение интерфейса gw-02](image/8.PNG){#fig:010 width=70%}

Просмотрим захватываемый с подключения маршрутизаторов и коммутаторов Wireshark соединения и следование пакетов ([рис. @fig:011]):

Здecь такжe фиксиpуютcя пοпытки TСP-cоeдинeния c peтpaнсмиссиями ЅΥΝ-пакeтoв οт ΡC1 к ΡС2,⁫ свидетельствующие ο пpоблeмах с дοcтaвкой данных.︌ В фонoвoм режиме мapшрутизатоp gw-03 oбмeниваетcя ОSРF Неllο-пакeтaми (в тοм чиcлe ІРv6 ΟЅΡFv3 нa aдpec ff02::5) и οтвечaeт нa зaпpocы RIPng,︎ пοдтверждaя активную paботу механизмοв динамичecкοй мapшpутизaции и обнаружeния coceдeй в ceти.︅

![Захват трафика Wireshark для OSPFv3](image/9.PNG){#fig:011 width=70%}

**7.3.2. Задание для самостоятельного выполнения**

**Таблица 7.3**  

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

В DIA составим схемы топологий L1 и L3 ([рис. @fig:012]-[рис. @fig:013]):

![Физическая топология L1](image/l1-2.PNG){#fig:012 width=70%}

![Логическая топология L3](image/l3-2.PNG){#fig:013 width=70%}

Откроем проект pr-gns3-rip-hw из предыдущей лабораторной. Запустим все устройства. Т.к. первичную настройку устройств мы уже производили, перейдём сразу к настройке OSPF ([рис. @fig:014]):

![Топология сети](image/10.PNG){#fig:014 width=70%}

Произведём настройку OSPFv2 для IPv4 на всех маршрутизаторах подобно основному заданию лабораторной ([рис. @fig:015]):

![Настройка OSPFv2 для IPv4](image/11.PNG){#fig:015 width=70%}

Также произведём настройку OSPFv3 для IPv6 на всех маршрутизаторах подобно основному заданию лабораторной ([рис. @fig:016]):

![Настройка OSPFv3 для IPv6](image/12.PNG){#fig:016 width=70%}

На маршрутизаторе msk-aeakunaeva-gw-02 отключим интерфейс eth0, после чего проверим таблицу маршрутизации на msk-aeakunaeva-gw-01 и снова пропингуем PC2 с PC1. Затем восстановим работу интерфейса и снова пропингуем, убедившись, что всё подключено успешно. Также пропингуем по IPv6 ([рис. @fig:017]-[рис. @fig:018]):

![Проверка успешности подключения OSPFv2](image/13.PNG){#fig:017 width=70%}

![Проверка успешности подключения OSPFv3](image/14.PNG){#fig:018 width=70%}


# Выводы

Я изучила принципы маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.

# Список литературы{.unnumbered} 

::: {#refs}
:::
