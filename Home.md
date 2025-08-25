# Zigbee реле 8х канальное от [DIY&Zi](https://t.me/Novgorod_DIYZi)

![RFS_R8X](https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_wiki.jpg)

Вот так выглядит мой релиз 8х канального zigbee реле на базе модуля RFstar с чипом CC2652p, который стал ремейком разработки от **Jager** проект [***МОДКАМ***](https://modkam.ru/2020/06/24/zigbee-rele-na-8-kanalov/).

![MODKAM](https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/MODKAM.jpg)

[![Relay8x](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://youtu.be/ytuvblyAoo0)  <sup>**- для желающих ссылка на подробное видео именно о реле МОДКАМ и его возможностях**</sup>

## Причины и цели создания моего релиза.

<div align="center">

***цель первая*** - замена морально устаревшего модуля zigbee сс2530 на современный RF star CC2652P с гнездом IPX для подключения внешней антенны.
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_MODUL.jpg"/>
<br><br>

добавлена возможность переключения перемычками входов между оптроном и DIO для прямого подключения внешних сенсоров к входам - "default"=OPTRON, а так же доступна смена режима коммутации GND (низкий уровень) или VCC (высокий уровень) - "default"=GND
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_8X_OPTO.jpg"/>
<br><br>

все входа подписаны с обратной стороны платы и добавлены отдельные входа DIO для подключения сенсоров 1Wire,Uart,I2C и дополнительно питание +3,3V/5v
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_8X_INPUT.jpg"/>
<br><br>

***цель вторая*** - заменить огромный старый БП на маленький вертикальный (с током от 0.7А до 2А) и добавить посадочное место для DC-DC XL1509 (что дает возможность питать модуль от 5/9/12/24V), добавить легко заменяемый предохранитель.
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_POWER.jpg"/>
<br><br>

***цель третья*** - предыдущие электромагнитные реле ALDP105/5A заменить на HF46F-G/5-HS1T с максимальным током 7A и кроватью (это дает возможность быстрой замены реле без пайки), на плате так же предусмотрена установка твердотельных SSR реле OMRON G3MB-202P-DC5 с максимальным током 2A (для коммутации 220 вольтовых нагрузок с высокими пусковыми токами - типа LED освещения)
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_7A.jpg"/>
<br><br>

***цель четвертая*** - уменьшить размер платы и корпуса с 8DIN до 5DIN (что дает существенную экономию места в щите)
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/files/RFS_R8X_3D2.jpg"/>
<br>

и вот такой у нас получился итоговый внешний вид платы rev.1.4
</div>

## Прошивка для данного реле, как собрать ее и прошить.


Прошивка для данного реле собрана в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), а актуальный релиз программы PTVO тут [***LaRFS_CC2652_RELAY8X download***](https://ptvo.info/download/ptvo-firmware-laRFS_CC2652_RELAY8X.zip)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_PTVO.jpg"/>
<br><br>
</div>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_RELAY8X/tree/main/files/FW_R8X_210825.rar) <sup>**- здесь можно скачать прошивку и конфиг файл для PTVO**</sup>
<br><br>
<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_PTVO1.jpg"/>
<br><br>

***ВНИМАНИЕ!*** не забудьте при сборке новой прошивки проверить, что включен SBL и активировать его на пин **P15**, иначе прошивка через USB не будет больше доступна! и исправить это можно будет только с помощью специального программатора.
<br><br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_FLASH1.jpg"/>
<br><br>

Первый способ прошивки через встроенный USB-UART CH340 [***драйвер тут***](https://www.wch-ic.com/downloads/CH341SER_EXE.html), с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases).<br>
Второй способ прошивки через DEBUG JTAG контакты на плате.<br>
Как прошивать с помощью [***J-link V9-V11***](https://aliexpress.ru/item/1005004471916630.html) описано в статье на сайте проекта [***МОДКАМ***](https://modkam.ru/2019/08/08/proshivaem-ss2538-s-pomoshhju-j-link/).<br>
</div>

Для заливки своей прошивки в реле через USB требуется:

1. отключить устройства от сетевого питания ! (обязательно)
2. зажать и не отпуская кнопку SBL подключить к USB, и далее залить прошивку с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_FLASH2.jpg"/>
<br><br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_ZGW.jpg"/>
после удачной прошивки Вы увидите вот такой результат
<br><br>
</div>

## Подключение реле к системам умного дома.

Для инициализации режима спаривания устройства требуется сделать любое из двух действий:
1. подать питание на устройство и 3-4 раза подряд нажать на кнопку RST
2. или включите питание, подождите 2 секунды, выключите питание, повторите этот цикл три раза.

Реле полностью поддерживается в [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html)(стандартный конвертер PTVO), [***ZHA***](https://www.home-assistant.io/integrations/zha/) (стандартные кластеры), [***HOMEd***](https://wiki.homed.dev/page/HOMEd), [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (228 конвертер PTVO), [***SPRUT HUB***](https://wiki.spruthub.ru/) и в [***Яндекс Zigbee HUB***](https://alice.yandex.ru/smart-home/hub)!

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_Z2M.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_ZHA.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_HOMED.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_SLS.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_SPRUT.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/RFS_R8X_YANDEX.jpg"/>
<br>
</div>

## Корпус и габариты

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_RELAY8X/blob/main/images/CASE_5DIN.jpg"/>
<br>

Плата реле устанавливается в [***корпус***](https://zigbee-shop.ru/catalog/goods/1131) заводского изготовления с креплением на DIN рейку (ширина равна 5 DIN)
</div>

## Незаданные вопросы и ответы на них

1. реле можно использовать для LED освещения, но сначала надо позаботиться о пусковых токах драйверов ваших осветителей (иначе контакты механических реле в конечном итоге залипнут, сварятся). 
    * [***Статья***](https://habr.com/ru/companies/wirenboard/articles/422197/) о пусковых токах разных потребителей (включая и бытовые Led лампочки).
    * [***Статья***](https://cs-cs.net/ostorozhno-svetodiody-pitanie-led-lamp) о последствиях для механических реле использования Led освещения.
    * [***Статья***](https://cs-cs.net/rele-ogranicheniya-puskovyx-tokov-led-lamp) про ограничение пусковых токов!
2. решение простое это ограничитель пусковых токов ([***первый***](https://www.meandr.ru/mrp-101-mrp-108), [***второй***](https://www.ozon.ru/product/modul-zashchity-kontaktov-mk-5-2-469062645/) , [***третий***](https://www.ozon.ru/product/modul-zashchity-kontaktov-mk-5-1-232778279/) пример)
3. решение не простое: использовать не механические реле с контактами, а твердотельные реле полупроводниковое SSR. Или штатное предусмотренное для монтажа на плату G3MB-202P или, если требуется более высокий ток коммутации, то внешнее (например [***первое***](https://aliexpress.ru/item/1005002503185415.html) , [***второе***](https://aliexpress.ru/item/1005001338901682.html) , [***третье***](https://aliexpress.ru/item/1005004711123546.html) , [***четвертое***](https://aliexpress.ru/item/1005005083392207.html))
4. устройство было изготовлено в больших количествах, прошло тестирование временем, более 3 лет эксплуатации. За это время было внесено много разных изменений и улучшений. И даже более того, с этого устройство был сделан тоже римейк и уже этот римейк сейчас продается вот [***ТУТ***](https://teletype.in/@zigbeeshop/eI8bEDMSNI1)!

## Видео гайд про это реле а также вся документация

[![RFS_R8X_V14](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://youtu.be/Tn3R1di0QQY)  <sup>**- подробное видео о моем релизе 8х канального реле от известного блогера Павла**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_RELAY8X/tree/main/files) <sup>**- Gerber/BOM/схема/Firmware для всех кто желает самостоятельно изготовить этот реле**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/r8x-mk-din5) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/RFS_CC2652_RELAY8X/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!