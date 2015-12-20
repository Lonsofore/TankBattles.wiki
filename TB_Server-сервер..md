### Состоит из 1 класса:

server.

### Описание 

main - запускает сервер и выдаёт сообщение "Awaiting Connection" (Ожидание подключения).

server -Обеспечивает соединение между двух и более ПК соединённых по локальной сети. Получает и отправляет данные ( координаты игроков, их здоровье, урон и т.п.) игрокам. 

### Примечание 

Для запуска сервера без игры необходимо создать скрип. 
Примеры скриптов:

для ОС Windows:

`REM Этот файл запустит сервер с параметрами: tcpпорт = 2054, udpпорт = 2007, карта = simple.map`

`server.exe 2054 2007 simple.map`

для ОС Linux:

 `#!/bin/bash`

 `#This file will create server with next param.: tcp=2054,udp=2007,map=simple.map`

 `./server 2054 2007 simple.map`

Для сборки необходима библиотека qt версии не менее 5.4.

Данное приложение тестировалось на ОС:

Windows x32: XP, Win7, Win10

Windows x64: Win7, Win8, Win10

Linux: Debian 8 x64(Cinnamon)

<a href="https://github.com/Lonsofore/TankBattles/wiki">Вернуться к оглавлению.</a>