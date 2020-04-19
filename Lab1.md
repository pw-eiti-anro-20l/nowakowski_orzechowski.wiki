# Uruchomienie:

Po przeniesieniu projektu do odpowiedniego folderu otworzyć nowy terminal i napisać:

_$ cd ~/catkin_ws_

_$ source devel/setup.bash_

_$ roslaunch lab01 lab01.launch_


Uruchomi się program z żółwikiem. W tym samym terminalu można nim sterować.

# Sterowanie:

góra - t

dół - g

lewo - f

prawo - h

# Pliki:

**/lab01/launch/lab01.launch** - plik wykonywalny. Potrzebny przy włączaniu naszego systemu. Definiujemy w nim węzły: sim (program z żółwiem) i controller (program do sterowania)

**/lab01/launch/scripts/talker.py** - program do obsługi klawiszy, jest tam zaimplementowana komunikacja pomiędzy sim a controller poprzez turtle1/cmd_vel

**lab01/CMakeList.txt** - załącza pliki catkin i moduł pythona dla ros, blokuje wykonanie jeśli brakuje pakietów

**lab01/package.xml** - zawiera podstawowe informacje o pakiecie i określa zależności odpowiedzialne za budowanie projektu, pliki wykonywalne itd.

# Graf:

![graph](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab01/rosgraph.png)

# Struktura:

**/controller, /sim** - nodes

**/turtle1/cmd_vel** - topics

Węzły (nodes) komunikują się między sobą za pomocą tematu (topic)