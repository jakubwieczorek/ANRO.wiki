# Lab2

Laboratorium numer 2 polegało na wykonaniu modelu manipulatora.

Uruchomienie modelu statycznego:

    `roslaunch anrobot_description staticDisplay.launch`

Uruchomienie modelu dynamicznego:

    `roslaunch anrobot_description movableDisplay.launch`

Do przekonwertowania parametrów theta na parametry xyz i rpy należy wykonać poniższe kroki:
1. Przejść do katalogu workspace
2. wpisać:

    `catkin_make

    ./devel/lib/Lab2/dh_to_urdf>`

# Pliki źródłowe
src/changeDhToUrdf.cpp

Plik przekształca paraemtry theta na xyz i rpy.

urdf/static.urdf
Plik zawiera model statyczny.

urdf/movable.urdf
Zawiera model dynamiczny manipulatora.

launch/staticdisplay.launch
Uruchamia robotic_state_publisher, z pliku static.urdf pobiera parametry i pokazuje model w rviz.

launch/movabledisplay.launch
Uruchamia robotic_state_publisher oraz joint_state_publisher, z pliku movable.urdf pobiera parametry. Uruchamia rviz, przedstawiając model robota.

# Komunikacja
Model ruchomy:

W modelu ruchomym joint_state_publisher uaktualnia dane robot_state_publishera, przekazyje je do rviza.

Model statyczny:

W modelu statycznym robot_state_publisher podaje dane do rviza.
[Dynamic](<a href=https://zapodaj.net/a268de85399a5.jpg.html>dynamic.jpg</a>)
![Static](<a href=https://zapodaj.net/a309c5c0059ad.jpg.html>static.jpg</a>)
[Static](<a href=https://zapodaj.net/a309c5c0059ad.jpg.html>static.jpg</a>)