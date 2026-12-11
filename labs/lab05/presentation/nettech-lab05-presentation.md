---
## Front matter
lang: ru-RU
title: Лабораторная работа №5
subtitle: Адресация IPv4 и IPv6. Настройка DHCP
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-10-25

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

# Информация

## Докладчик

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

  * Акунаева Антонина Эрдниевна
  * студент ФФМиЕН, НПИбд-02-24
  * Российский университет дружбы народов
  * [1032240492@rudn.ru](mailto:1032240492@rudn.ru)
  * <https://github.com/Akuxee>

:::
::: {.column width="30%"}

![](./image/aeakunaeva.PNG)

:::
::::::::::::::

# Цели и задачи

- Получение навыков настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6.  

Требуется настроить на маршрутизаторе, имеющим адрес 10.0.0.1, DHCP-сервис по распределению IPv4-адресов из диапазона 10.0.0.2 – 10.0.0.253, настроить получение адреса по DHCP на узле (PC), а также исследовать пакеты DHCP.

# Материалы и методы

- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- GNS3 VM 3.0.6
- GNS3 3.0.6
- Wireshark

# Выполнение лабораторной работы

## Топология сети №1

![](image/1.PNG){#fig:001 width=70%}

## Настройка маршрутизатора VyOS

![](image/2.PNG){#fig:002 width=70%}

## Настройка маршрутизатора VyOS

![](image/3.PNG){#fig:003 width=70%}

## Настройка адресации IPv4 на маршрутизаторе VyOS

![](image/4.PNG){#fig:004 width=70%}

## Просмотр статистики DHCP-сервера и ввыданных адресов

![](image/5.PNG){#fig:005 width=70%}

## Просмотр статистики DHCP-сервера и ввыданных адресов

![](image/6.PNG){#fig:006 width=70%}

## Настройка PC1

![](image/7.PNG){#fig:007 width=70%}

## Настройка PC1

![](image/8.PNG){#fig:008 width=70%}

## Захват трафика Wireshark

![](image/9.PNG){#fig:009 width=70%}

## Топология сети №2

![](image/10.PNG){#fig:010 width=70%}

## Настройка адресации IPv6 на маршрутизаторе

![](image/11.PNG){#fig:011 width=70%}

## Настройка адресации IPv6 на маршрутизаторе

![](image/12.PNG){#fig:012 width=70%}


# Выводы

Я получила навыки настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6.

