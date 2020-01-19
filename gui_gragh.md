This class represents the gui of the gragh.
by this class,a canvas is shown to the user and with the folowing items:
Manual Game,
Automatic Game,
Scenario Number.
each item is a butten with actionlisiner,sent to a the function paint() to implement the action the user asked for.

the class suport the folowing action:
initGUI()-creat the canvas
paint()-paint the current staus in our graph,use private function like:
                 fruitEdge() to clear the data pulled from server.
                 start_of_game()-pull the data of this senario from server (jsion files and call the server start the game.
paintAutomatic()-paint the automatic game.
paintManual()-paint the manual game.
choose_num()-choose num of senarion by user.
oneOfThem()-falge to sent to outomatic game or 