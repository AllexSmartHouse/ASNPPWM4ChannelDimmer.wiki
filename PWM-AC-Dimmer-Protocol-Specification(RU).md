Протокол является расширение базового протокола:  
https://github.com/AllexSmartHouse/AllexSerialNetworkProtocol/wiki/Protocol-Specification(RU)

Тип устройства(пакет INFO):  
PWM_4C_AC_DIMMER

# Дополнительные пакеты
## Пакет REQUEST_SETTINGS  
0x05 < slave address> 0x03 0x01 0x00 < host address> < checksum>
Пакет с высоким приоритетом(0x05), для устройства с адресом(slave address), 3 байта данных(0x03), команды устройства(0x01), команда REQUEST_SETTINGS(0x00), адрес отправителя(host address), контрольная сумма(checksum)
При получении данного пакета, устройство должно ответить пакетом RESPONSE_SETTINGS

## Пакет RESPONSE_SETTINGS  
0x05 < host address> 0x07 0x01 0x01 < slave address> < channel 1 min> < channel 2 min> < channel 3 min> < channel 4 min> < checksum>
Пакет с высоким приоритетом(0x05), для устройства с адресом(host address), 7 байт данных(0x07), команды устройства(0x01), команда RESPONSE_SETTINGS(0x01), адрес отправителя(slave address), минимальное значения диммирования для канала 1(channel 1 min), минимальное значения диммирования для канала 2(channel 2 min), минимальное значения диммирования для канала 3(channel 3 min), минимальное значения диммирования для канала 4(channel 4 min), контрольная сумма(checksum)  
Устройства отправляет настройки  

## Пакет SET_SETTINGS
0x05 < slave address> 0x06 0x01 0x02 < channel 1 min> < channel 2 min> < channel 3 min> < channel 4 min> < checksum>  
Пакет с высоким приоритетом(0x05), для устройства с адресом(slave address), 6 байт данных(0x06),команды устройства(0x01), команда SET_DIMMER_ADDRESS(0x02), минимальное значения диммирования для канала 1(channel 1 min), минимальное значения диммирования для канала 2(channel 2 min), минимальное значения диммирования для канала 3(channel 3 min), минимальное значения диммирования для канала 4(channel 4 min), контрольная сумма(checksum)  
При получении данного пакета, устройство должно изменить настройки на переданные. Данные изменения перманентны и должны быть сохранены устройством.  

## Пакет SET_DIMMER_STATE
0x05 < slave address> 0x07 0x01 0x03 < channel 1> < channel 2> < channel 3> < channel 4> < time> < checksum>  
Пакет с высоким приоритетом(0x05), для устройства с адресом(slave address), 7 байт данных(0x07),команды устройства(0x01), команда SET_DIMMER_STATE(0x03), значение 1 канала(channel 1), значение 2 канала(channel 2), значение 3 канала(channel 3), значение 4 канала(channel 4), время в мс за которое яркость должна смениться на 1 единицу(time), контрольная сумма(checksum)  
При получении данного пакета диммер должен плавно изменить значение ШИМ для каналов с указанной скоростью.