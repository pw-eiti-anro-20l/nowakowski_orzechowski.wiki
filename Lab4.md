# Opis:
Na laboratoriach czwartych były 2 zadania do wykonania. W pierwszym trzeba było wykonać węzeł interpolujący trajektorię w przestrzeni konfiguracyjnej, a w drugim węzeł, który generował pozycje pewnego układu w przestrzeni operacyjnej.

# Uruchamianie:
Pierwsza konsola:

_$ source devel/setup.bash_ - w katalogu catkin_ws

_$ roslaunch lab4 main.launch_

Druga konsola (w zależności od zadania):

_$ source devel/setup.bash_ - w katalogu catkin_ws

_$ rosrun lab4 jint.py_ - zad1

_$ rosrun lab4 oint.py_ - zad2

Trzecia konsola (w zależności od zadania):

_$ source devel/setup.bash_ - w katalogu catkin_ws

_$ rosservice call /jint_control_srv "{base_link_link1: 0.0, link1_link2: 0.0, link2_link3: 0.0, time: 0.0, type: 'linear'}"_ - zad1

_$ rosservice call /oint_control_srv "{x: 0.0, y: 0.0, z: 0.0, qx: 0.0, qy: 0.0, qz: 0.0, qw: 0.0, time: 0.0, type: 'linear'}"_ - zad2

*(zamiast 'linear' może być 'spline')

# Pliki:

* config/urdf_params.yaml - zawiera przeliczone paramatry DH na reprezentacje przystosowaną do URDF.

* launch/main.launch - launch, uruchamia rviz

* rviz/config.rviz - zawiera ustawienia startowe rviz

* src/interpolation.py - moduł odpowiadający za interpolację ruchu

* src/jint.py - pilk wykonywalny - odpowiada za uruchomienie węzła jint

* src/oint.py - plik wykonywalny - odpowiada za uruchomienie węzła oint

* src/set_robot_position.py - moduł odpowiadający za rozwiązanie prostego zagadnienia kinematyki

* src/start_oint.py - plik wykonywalny odpowiadający za ustawienie poseStamped w punkcie 0.0

* srv/jint.srv - określa request w service typu jint

* srv/oint.srv - określa request w service typu oint

* urdf/robot2.xacro - zawiera opis badanego robota w rviz

# Struktura:

* Oint:

![oint_g](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/102697352_911189532637718_7001461334374088704_n.png)

* Jint:

![jint_g](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/101528565_563963184306115_7664821017516179456_n.png)

# Działanie:

* Oint:

![oint](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/101370507_664291101088973_8970093078060728320_n.png)

Na rysunku widzimy przemieszczony układ współrzędnych i trajektorię po której się przemieścił. Układ nie jest związany z robotem.

* Jint:

![jint](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/102601901_292620018798005_1656198793030270976_n.png)

![xd](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/JOINT.png) 

Na rysunkach widzimy trajektorie przemieszczenia się końcówki robota, obliczona interpolacją liniową w pierwszym przypadku i trapezową w drugim. Obie metody dobrze radzą sobie z tym zadaniem.

* Testy

Za pomocą rqt_plot wykonano testy dla ruchów przy interpolacji liniowej:
![a](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtointlinecmd.png)

Przy ostatnim ruchu:
![s](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtoint1.png)

![e](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtointrviz.png)

Oraz przy interpolacji trapezowej:
![d](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtointsplinecmd.png)

![d](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtointspline1.png)

![ff](https://github.com/pw-eiti-anro-20l/nowakowski_orzechowski/blob/master/lab4/screeny/rqtointsplinerviz.png)

Porównując wykresy można zauważyć, że w przypadku interpolacji liniowej wartości zmieniają się liniowo, a w przypadku trapezowej, liniowość nie jest zachowana. Są to cechy charakteryzujące te metody.

Podczas pacy zauważyliśmy, że częstotliwość publikowania się różni od zadanej. Jest to spowodowane tym, że nie jest to system czasu rzeczywistego, a równolegle z tym działają też inne wątki, które mogą to zakłócać.