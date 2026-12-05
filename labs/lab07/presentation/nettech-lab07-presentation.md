---
## Front matter
lang: ru-RU
title: Лабораторная работа №7
subtitle: Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу OSPF
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-12-05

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

- Изучение принципов маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.  

1. Продублируйте в отчёте таблицы адресации (табл. 7.1, табл. 7.2).  

2. В любом графическом редакторе (например, DIA) схематично изобразите моделируемую сеть. Разработайте схемы L1 и L3, ориентируясь на данные из таблиц адресации. Схемы добавьте в отчёт.  

3. Настройте OSPFv2 и OSPFv3 на устройствах.  

4. Выполнить самостоятельное задание.  

# Материалы и методы

- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- GNS3 VM 3.0.6
- GNS3 3.0.6
- Wireshark

# Выполнение лабораторной работы

## Топология сети

![](image/1.PNG){#fig:001 width=70%}

## Настройка OSPFv2 для IPv4

![](image/2.PNG){#fig:002 width=70%}

## Проверка соединения

![](image/3.PNG){#fig:003 width=70%}

## Отключение и включение интерфейса gw-02

![](image/4.PNG){#fig:004 width=70%}

## Захват трафика Wireshark для OSPFv2

![](image/5.PNG){#fig:005 width=70%}

## Настройка OSPFv3 для IPv6

![](image/6.PNG){#fig:006 width=70%}

## Проверка соединения

![](image/7.PNG){#fig:007 width=70%}

## Отключение и включение интерфейса gw-02

![](image/8.PNG){#fig:008 width=70%}

## Захват трафика Wireshark для OSPFv3

![](image/9.PNG){#fig:009 width=70%}

## Топология сети

![](image/10.PNG){#fig:010 width=70%}

## Настройка OSPFv2 для IPv4

![](image/11.PNG){#fig:011 width=70%}

## Настройка OSPFv3 для IPv6

![](image/12.PNG){#fig:012 width=70%}

## Проверка успешности подключения OSPFv2

![](image/13.PNG){#fig:013 width=70%}

## Проверка успешности подключения OSPFv3

![](image/14.PNG){#fig:014 width=70%}


# Выводы

Я изучила принципы маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.

