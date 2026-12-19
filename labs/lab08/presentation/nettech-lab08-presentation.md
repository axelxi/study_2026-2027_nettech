---
## Front matter
lang: ru-RU
title: Лабораторная работа №8
subtitle: Адресация IPv4 и IPv6. Туннелирование IPv6 поверх IPv4
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-12-19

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

- Изучение принципов маршрутизации в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.  

Заданы две IPv6-сети и IPv4-сеть (рис. 8.1). Требуется организовать туннель IPv6 поверх IPv4, позволяющий передавать данные из одной IPv6-сети в другую IPv6-сеть через сеть IPv4. Назначаемые устройствам сети адреса указаны в табл. 8.1.  

# Материалы и методы

- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- GNS3 VM 3.0.6
- GNS3 3.0.6
- Wireshark

# Выполнение лабораторной работы

## Топология сети

![](image/1.PNG){#fig:001 width=70%}

## Присваивание адресов PC1 и PC2

![](image/2.PNG){#fig:002 width=70%}

## Первичная настройка маршрутизаторов

![](image/3.PNG){#fig:003 width=70%}

## Настройка адресов на интерфейсах маршрутизаторов

![](image/4.PNG){#fig:004 width=70%}

## Анализ трафика Wireshark

![](image/5.PNG){#fig:005 width=70%}

## Подключение RIP на маршрутизаторах

![](image/6.PNG){#fig:006 width=70%}

## Создание туннеля IPv6 через IPv4

![](image/7.PNG){#fig:007 width=70%}

## Настройка статической маршрутизации

![](image/8.PNG){#fig:008 width=70%}

## Анализ трафика Wireshark

![](image/9.PNG){#fig:009 width=70%}


# Выводы

Я изучила принципы маршрутизации в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.

