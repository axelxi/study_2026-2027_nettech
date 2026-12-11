---
## Front matter
title: "Отчёт по лабораторной работе №5"
subtitle: "Адресация IPv4 и IPv6. Настройка DHCP"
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

Получение навыков настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6. [@TUIS-lab]

# Задание

Требуется настроить на маршрутизаторе, имеющим адрес 10.0.0.1, DHCP-сервис по распределению IPv4-адресов из диапазона 10.0.0.2 – 10.0.0.253, настроить получение адреса по DHCP на узле (PC), а также исследовать пакеты DHCP.  

# Выполнение лабораторной работы

**5.3.1. Настройка DHCP в случае IPv4**

Запустим GNS3 VM и GNS3. Создадим новый проект pr-gns3-dhcp, в рабочем пространстве расположим устройства согласно топологии сети и зададим корректные наименования. Включим захват трафика на соединении между коммутаторов и маршрутизатором ([рис. @fig:001]):

![Топология сети №1](image/1.PNG){#fig:001 width=70%}

На маршрутизаторе в терминале перейдём в режим конфигурировавния и изменим имя устройства и доменное, заменим системного пользователя, заданного по умолчанию, на нашего aeakunaeva и зададим для него пароль, удалим указание на назначение ip-адреса по dhcp для интерфейса eth0 ([рис. @fig:002]-[рис. @fig:003]):

```
configure
set system host-name aeakunaeva-gw-01
set system domain-name aeakunaeva.net
set system login user aeakunaeva authentication plaintext-password [пароль]
del interfaces ethernet eth0 address dhcp
commit
save
exit
exit
aeakunaeva
[пароль]
configure
delete system login user vyos
commit
save
```

![Настройка маршрутизатора VyOS](image/2.PNG){#fig:002 width=70%}

![Настройка маршрутизатора VyOS](image/3.PNG){#fig:003 width=70%}

На маршрутизаторе под созданным пользователем aeakunaeva перейдём в режим конфигурирования и настроим адресацию IPv4 ([рис. @fig:004]):

```
set interfaces ethernet eth0 address 10.0.0.1/24
```

Добавим конфигурацию DHCP-сервера на маршрутизаторе VyOS ([рис. @fig:005]):

```
set service dhcp-server shared-network-name aeakunaeva domain-name aeakunaeva.net
set service dhcp-server shared-network-name aeakunaeva name-server 10.0.0.1
set service dhcp-server shared-network-name aeakunaeva subnet 10.0.0.0/24 default-router 10.0.0.1
set service dhcp-server shared-network-name aeakunaeva subnet 10.0.0.0/24 range hosts start 10.0.0.2
set service dhcp-server shared-network-name aeakunaeva subnet 10.0.0.0/24 range hosts stop 10.0.0.253
commit
save
exit
```

![Настройка адресации IPv4 на маршрутизаторе VyOS](image/4.PNG){#fig:004 width=70%}
 
Для просмотра статистики DHCP-сервера и выданных адресов используем команды ([рис. @fig:005]-[рис. @fig:006]):

```
show dhcp server statistics
ushow dhcp server leases
```
 
![Просмотр статистики DHCP-сервера и ввыданных адресов](image/5.PNG){#fig:005 width=70%}

![Просмотр статистики DHCP-сервера и ввыданных адресов](image/6.PNG){#fig:006 width=70%}

Настроим оконечное устройство PC1 ([рис. @fig:007]-[рис. @fig:008]):

```
ip dhcp -d
save
```

Проверим конфигурацию IPv4 на узле, пропингуя маршрутизатор:

```
show ip
ping 10.0.0.1 -c 2
```

![Настройка PC1](image/7.PNG){#fig:007 width=70%}

![Настройка PC1](image/8.PNG){#fig:008 width=70%}

В окне Wireshark убедимся, что пакеты передаются по DHCP ([рис. @fig:009]):

![Захват трафика Wireshark](image/9.PNG){#fig:009 width=70%}

**5.3.2. Настройка DHCP в случае IPv6**

В предыдущем проекте в рабочем пространстве дополним сеть, разместив и соединив устройства в соответствии с топологией. Используем хост (клиент) Alma Linux и Alpine Linux Virt appliance. Зададим требуемые наименования для устройств. Включим захват трафика на соединениях между маршрутизатором gw-01 и коммутаторами sw-02 и sw-03. ([рис. @fig:010]):

![Топология сети №2](image/10.PNG){#fig:010 width=70%}

Настроим адресацию IPv6 на маршрутизаторе gw-01 ([рис. @fig:011]):

```
configure
set interfaces ethernet eth1 address 2000::1/64
set interfaces ethernet eth2 address 2001::1/64
show interfaces
commit
save
```

Настроим также DHCPv6 без отслеживания состояния (DHCPv6 Stateless configuration) ([рис. @fig:012]):

```
set service router-advert interface eth1 prefix 2000::/64
set service router-advert interface eth1 other-config-flag
set service dhcpv6-server shared-network-name aeakunaeva-stateless
set service dhcpv6-server shared-network-name aeakunaeva-stateless subnet 2000::0/64
set service dhcpv6-server shared-network-name aeakunaeva-stateless common-options name-server 2000::1
set service dhcpv6-server shared-network-name aeakunaeva-stateless common-options domain-search aeakunaeva.net
commit
save
run show configuration
```

![Настройка адресации IPv6 на маршрутизаторе](image/11.PNG){#fig:011 width=70%}

![Настройка DHCPv6 Stateless configuration](image/12.PNG){#fig:012 width=70%}


# Выводы

Я получила навыки настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6.

# Список литературы{.unnumbered} 

::: {#refs}
:::
