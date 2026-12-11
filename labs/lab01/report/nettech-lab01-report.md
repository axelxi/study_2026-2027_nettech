---
## Front matter
title: "Отчёт по лабораторной работе №1"
subtitle: "Подготовка экспериментального стенда GNS3"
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

Установка и настройка GNS3 и сопутствующего программного обеспечения. [@TUIS-lab]

# Задание

1. Установить GNS3-all-in-one, GNS3 VM, проверить корректность запуска (см. раздел 1.4).  

2. Импортировать в GNS3 образ маршрутизатора FRR (см. раздел 1.5.1).  

3. Импортировать в GNS3 образ маршрутизатора VyOS (см. раздел 1.5.2).  

4. Проверить корректность работы маршрутизаторов FRR и VyOS (см. раздел 1.5.3).  

# Выполнение лабораторной работы

**1.4.1. Установка GNS3-all-in-one**

Установим GNS3 через PowerShell на Windows, введя в командной строке ([рис. @fig:001]):

```
choco install gns3 -y
```

Предварительно мы установили все необходимые для выполнения лабораторных работ дополнения, требуемые на странице ТУИС курса. Ждём завершения установки и в появившемся графическом окне нажимаем Next всякий раз, но на выборе компонентов отметим необходимые нам MSVC Runtime, GNS3-Desktop, GNS3-VM, Tools.

![Установка GNS3](image/1.PNG){#fig:001 width=70%}

Далее в GNS3 VM выберем VirtualBox, т.к. будем работать через него ([рис. @fig:002]):

![Выбор GNS3 VM](image/2.PNG){#fig:002 width=70%}

Завершаем установку GNS3 ([рис. @fig:003]):

![Завершение установки GNS3](image/3.PNG){#fig:003 width=70%}

**1.4.2. Установка GNS3 VM для VirtualBox**

Открываем Oracle VirtualBox и выбираем Файл -> Импорт конфигураций, где укажем местоположение распакованного скачанного ранее образа из архива GNS3.VM.VirtualBox.номер_версии.zip ([рис. @fig:004]):

![Импорт конфигураций GNS3 VM: Источник](image/4.PNG){#fig:004 width=70%}

В окне Свойства выбираем Политику MAC-адреса как Сгенерировать новые MAC-адреса всех сетевых адаптеров и импортируем после ([рис. @fig:005]):
 
![Импорт конфигураций GNS3 VM: Свойства](image/5.PNG){#fig:005 width=70%}

Откроем для GNS3 VM Машина -> Настроить и выберем опцию Система, где отметим нужное нам количество памяти (4096 МБ) ([рис. @fig:006]):

![GNS3 VM Настройки: Система](image/6.PNG){#fig:006 width=70%}

Во вкладке Процессор отметим 4 ЦПУ и поставим влажок на Nested VT-x/AMD-V ([рис. @fig:007]):

![GNS3 VM Настройки: Процессор](image/7.PNG){#fig:007 width=70%}

Во вкладке слева выберем опцию Сеть и во вкладке Адаптер 1 тип подключения выберем как Виртуальный адаптер (хоста) ([рис. @fig:008]):

![GNS3 VM Настройки: Сеть](image/8.PNG){#fig:008 width=70%}

**1.4.3. Запуск экземпляра GNS3 в VirtualBox**

Запустим GNS3 VM в VirtualBox, затем приложение gns3. При первом запуске приложения gns3 запускается мастер настройки, в котором выбираем первый способ работы с gns3 «Run appliance in a virtual machine», следующие настройки оставляем прежними, но выбираем IP-адрес привязки хоста, находящегося в подсети VirtualBox  ([рис. @fig:009]):

![Запуск GNS3 VM и GNS3](image/9.PNG){#fig:009 width=70%}

**1.5.1. Добавление образа маршрутизатора FRR**

В GNS3 на левой боковой панели выберем просмотр маршрутизаторов и нажмём на New template. В новом окне выберем рекомендуемое верхнее значение (устанавливать образ с GNS3-сервера) ([рис. @fig:010]):

![Добавление образа маршрутизатора FRR](image/10.PNG){#fig:010 width=70%}

Выберем среди Routers образ FRR и установим на Install ([рис. @fig:011]):

![Добавление образа маршрутизатора FRR](image/11.PNG){#fig:011 width=70%}

Выбираем нужную нам версию (требуется заранее скачать образ .qcow2 из Интернета) и устанавливаем ([рис. @fig:012]-[рис. @fig:013]):

![Добавление образа маршрутизатора FRR](image/12.PNG){#fig:012 width=70%}

![Добавление образа маршрутизатора FRR](image/13.PNG){#fig:013 width=70%}

В левой панели в рабочем пространстве появится образ устройства FRR. Настроим образ маршрутизатора, щёлкнув ПКМ на нём и выберем в меню Configure template. Во вкладке General settings в поле On close выберем Send the shutdown signal (ACPI), а во вкладке HDD поставим галочку на Automatically create a config disk on HDD ([рис. @fig:014]-[рис. @fig:015]):

![Настройка маршрутизатора FRR](image/14.PNG){#fig:014 width=70%}

![Настройка маршрутизатора FRR](image/15.PNG){#fig:015 width=70%}

**1.5.2. Добавление образа маршрутизатора VyOS**

Повторяем действия, добавляя через New template маршрутизатор VyOS. Выбираем его в списке Routers, выбираем заранее установленную нужную версию .qcow2 и устанавливаем ([рис. @fig:016]-[рис. @fig:017]):

![Добавление образа маршрутизатора VyOS](image/16.PNG){#fig:016 width=70%}

![Добавление образа маршрутизатора VyOS](image/17.PNG){#fig:017 width=70%}

На ПКМ настроим образ маршрутизатора, открыв Configure template для VyOS. Во вкладке General settings в поле On close выберем Send the sutdown signal (ACPI), а во вкладке HDD поставим галчоку на Automatically create a config disk on HDD ([рис. @fig:018]):

![Настройка маршрутизатора VyOS](image/18.PNG){#fig:018 width=70%}

**1.5.3. Проверка работоспособности установленного ПО**

Создадим новый проект PR-01 в GNS3. В рабочей области разместим маршрутизатор FRR и на ПКМ по нему запустим на Start, а затем откроем консоль на Console. После запуска в консоли появится приглашение frr#. Введём в терминале ([рис. @fig:019]):

```
show version
```

Отобразится версия маршрутизатора, значит всё выполнено корректно.

![Проверка работоспособности маршрутизатора FRR](image/19.PNG){#fig:019 width=70%}

Повторяем, но с маршрутизатором VyOS: переносим в рабочую область, запускаем и открываем консоль, где после приглашения пишем ([рис. @fig:020]):

```
show version
```

Отобразится версия 1.3.3 VyOS - всё выполнено корректно. Выключим через:

```
poweroff
```

И через File -> Quit выключим GNS3 и GNS3 VM.

![Проверка работоспособности маршрутизатора VyOS](image/20.PNG){#fig:020 width=70%}

# Выводы

Я установила и настроила GNS3 и сопутствующее программное обеспечение.

# Список литературы{.unnumbered} 

::: {#refs}
:::
