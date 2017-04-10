# Lab2

Laboratorium numer 2 polegało na wykonaniu modelu manipulatora.

Uruchomienie modelu statycznego:

    `roslaunch Lab2 static.launch`

Uruchomienie modelu dynamicznego:

    `roslaunch lab2 dynamic.launch`

Do przekonwertowania parametrów theta na parametry xyz i rpy należy wykonać poniższe kroki:
1. Przejść do katalogu workspace
2. wpisać:

    `catkin_make

    ./devel/setup.bash>`

# Pliki źródłowe
src/changeDhToUrdf.cpp 

Plik przekształca paraemtry theta na xyz i rpy.

urdf/static.urdf
Plik zawiera model statyczny.

urdf/dynamic.urdf
Zawiera model dynamiczny manipulatora.

launch/static.launch
Uruchamia robotic_state_publisher, z pliku static.urdf pobiera parametry i pokazuje model w rviz.

launch/dynamic.launch
Uruchamia robotic_state_publisher oraz joint_state_publisher, z pliku dynamic.urdf pobiera parametry. Uruchamia rviz, przedstawiając model robota.

# Modele
Model ruchomy:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab2/urdf/dynamic.jpg"></img>
W modelu ruchomym joint_state_publisher uaktualnia dane robot_state_publishera, przekazyje je do rviza.

Model statyczny:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab2/urdf/static.jpg"></img>
W modelu statycznym robot_state_publisher podaje dane do rviza.

# Komunikacja
Model ruchomy:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab2/dynamic.png"></img>


Model statyczny:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab2/static.png"></img>
