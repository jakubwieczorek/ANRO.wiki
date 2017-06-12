# Lab4
Uruchomienie zadania:

wpisać w lini komend:

```bash 
source /catkin_ws/devel/setup.bash
roslaunch lab4_2.launch.launch
```

# Pliki źródłowe 

    src/jint.cpp

Węzeł jint interpolujący trajektorię końcówki mnipulatora w przestrzeni konfiguracyjnej.

    src/oint.cpp

Węzeł oint interpolujący trajektorię układu niezwiązanego z robotem w przestrzeni konfiguracyjnej.

    srv/jint_control_srv.srv

Serwis używany przy zadawaniu celu węzłowi jint.

    srv/oint_control_srv.srv

Serwis używany przy zadawaniu celu węzłowi oint.

    urdf.rviz

Plik konfiguracyjny rviz (do wizualizacji)

    urdf2.rviz

Plik konfiguracyjny rviz (do wizualizacji drugiej części zadania)

    launch/zadanie4.launch

Uruchamia wizualizację robota oraz węzeł jint.

    launch/zadanie4_2.launch

Uruchamia wizualizację układu niezwiązanego z robotem oraz węzeł oint.

```C++

```

# Komunikacja:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/lab4/rosgraph.png"></img>

<img src="https://github.com/jakubwieczorek/ANRO/blob/master/lab4/rosgraph1.png"></img>