# Opis:

Pakiet Zad3 służy do rozwiązywania prostego zadania kinematyki manipulatora - obliczania pozycji końcówki przy danych parametrach D-H jego członów oraz ich położeniach. Zadanie to wykonywane jest w dwóch wariantach - z użyciem biblioteki KDL lub bez. Następnie manipulator (pozycja jego końcówki) wizualizowana jest w programie RViz.

# Uruchomienie:

Po przeniesieniu projektu do odpowiedniego folderu otworzyć nowy terminal i napisać:

_$ cd ~/catkin_ws_

_$ catkin_make_

_$ source devel/setup.bash_

_$  roslaunch zad3 joints_blocked.launch

_$  roslaunch zad3 joints_movable.launch - nowy terminal

_$  roslaunch zad3 NoKDL.launch - nowy terminal

_$  roslaunch zad3 YesKDL.launch - nowy terminal

# Pliki:

* **joints_blocked.launch** - uruchamia nieruchomy model robota
* **joints_movable.launch** - uruchamia nieruchomy model robota
* **NoKDL.launch** - uruchamia nieruchomy model robota
* **YesKDL.launch** - uruchamia nieruchomy model robota
* **dh2urdf.py** - uruchamia nieruchomy model robota
* **noKDL.py** - uruchamia nieruchomy model robota
* **KDL.py** - uruchamia nieruchomy model robota
* **joints_blocked.urdf** - uruchamia nieruchomy model robota
* **joints_movable.urdf** - uruchamia nieruchomy model robota
* **dh_data.json** - uruchamia nieruchomy model robota
* **restrictions.json** - uruchamia nieruchomy model robota
* **urdf.yaml** - uruchamia nieruchomy model robota

# Robot:

![robot](https://raw.githubusercontent.com/nowaq99/xyz/master/Nowy%20obraz%20mapy%20bitowej.bmp)

# Graf:

![graph](https://raw.githubusercontent.com/nowaq99/xyz/master/ss.bmp)

# Wykresy:

![w1](https://raw.githubusercontent.com/nowaq99/xyz/master/a.bmp)
![w2](https://raw.githubusercontent.com/nowaq99/xyz/master/d.bmp)