# Opis:

Pakiet  lab 2  umożliwia nam:
* przeliczanie parametrów D-H manipulatora do postaci par RPY-Translacja
* wizualizację projektu w wersji statycznej
* wizualizację projektu w wersji dynamicznej - umożliwiającej manipulowanie konfiguracją w czasie wizualizacji

Program przyjmuje jako dane plik z parametrami notacji DH robota. Jego zadaniem jest go zwizualizować jako nieruchomego lub ruchomego. Parametry DH przetwarzane są na parametry do robota definiowanego w pliku urdf.

# Uruchomienie:

Po przeniesieniu projektu do odpowiedniego folderu otworzyć nowy terminal i napisać:

_$ cd ~/catkin_ws_

_$ catkin_make_

_$ source devel/setup.bash_

_$ roslaunch lab2 fixed.launch_ - dla wersji statycznej

_$ roslaunch lab2 moving.launch_ - dla wersji ruchomej

# Konfiguracja parametrów manipulatora

Należy wypełnić wektory parametrów D-H w /nazwa_katalogu_roboczego/src/lab2/param/dhparams.yaml a następnie uruchomić skrypt do przeliczania parametrów D-H na wielkości potrzebne do UDRF. Wystarczy wpisać:

_$ roslaunch lab02 dh2urdf.launch_

# Struktura:

**Robot statyczny:**
* węzeł robota
* węzeł robot_state_publisher
* topic /tf (pobiera informacje od robot_state_publisher)

**Robot ruchomy:**
* węzeł robota
* węzeł robot_state_publisher
* węzeł joint_state_publisher
* topic /tf (pobiera informacje od robot_state_publisher)
* topic /joint_states (pobiera informacje od joint_state_publisher)

# Pliki:

* **dh2urdf.cpp** - tworzy plik typu yaml z parametramiwczytywanymi do pliku urdf
* **urdf** - zawiera definicję robota na podstawie podanych parametrów notacji D-H
* **dh2urdf.launch** - definiuje dh2urdf i uruchamia dhparams.yaml
* **fixed.urdf** - definicja robota statycznego
* **fixed.launch** - definiuje 2 węzły typu robot_state publisher, przyjmujący parametr robot_description oraz rviz
* **moving.urdf** - definicja robota ruchomego
* **moving.launch** - oprócz tego co definiuje fixed.launch, ma dodatkowy węzeł typu joint_state_publisher
* **urdfparams.yaml** - wygenerowany plik definiujący długości ramion