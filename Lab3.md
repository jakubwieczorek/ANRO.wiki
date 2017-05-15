# Lab2

Laboratorium numer 2 polegało na wykonaniu modelu manipulatora.

Uruchomienie modelu:
     `source /catkin_ws/devel/setup.bash`
     `roscore`
     `roslaunch Lab3 dkin.launch`

# Pliki źródłowe 
kdl_dkin.cpp
nonkdl_dkin.cpp

# Modele
Model ruchomy:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab3/urdf/dynamic.jpg"></img>
W modelu ruchomym joint_state_publisher uaktualnia dane robot_state_publishera, przekazyje je do rviza.

# Komunikacja
Model ruchomy:
<img src="https://github.com/jakubwieczorek/ANRO/blob/master/Lab3/dynamic.png"></img>
