# SPEED HIGHWAY.
## The project.
### General description.
This project involves the creation of a game that use the player's ability to balance.
By using the Python OpenCV library you can capture the red colored objects and use them to make a machine move on the screen through the PyGame library.
the goal is not to get hit by cars arriving in the opposite direction.
### Descrption of internship experience and IIT collaboration.
The experience carried out in the two weeks of internship allowed us to increase our skills in the use of python. We discovered a new library: OpenCV, and increase the use of the other library: PyGame.
we really liked the idea of ​​writing a video game to help the motor skills of people with problems like multiple sclerosis.
### Detailed description.
By using the Python OpenCV library we're able to capture on the screen all the red colored objects present in the range of the camera.

![](https://github.com/4arob-error404/Immagini/blob/main/schermateVideocamera.png)

The player should wear a red marker on the chest and by moving his chest left and right while he's standing on his feet he's able to move a car on the screen.

![](https://github.com/4arob-error404/Immagini/blob/main/immagineGioco.png)

The goal of the player is not to get hit by the car arriving in the opposite direction.
If the player get hit he lose a life.

![](https://github.com/4arob-error404/Immagini/blob/main/vita.png)

He has three lives, so, when he gets hit the third time he lose.

![](https://github.com/4arob-error404/Immagini/blob/main/gameOver.png)

If you're too slow don't worry! We have insert a turbo for you!

![](https://github.com/4arob-error404/Immagini/blob/main/turbo.png)

You also have a score so you can increase you're ability to play the game. Everytime you pass a row of cars you're score increase of 100, when you get the turbo you're score goes SUPERSONIC!

![](https://github.com/4arob-error404/Immagini/blob/main/punteggio.png)

We have drawn different cars, so you don't get bored.
![](https://github.com/4arob-error404/Immagini/blob/main/Ambulanza.png)
![](https://github.com/4arob-error404/Immagini/blob/main/giocatore.png)
![](https://github.com/4arob-error404/Immagini/blob/main/macchinaAzzurra.png)
![](https://github.com/4arob-error404/Immagini/blob/main/macchinaGialla.png)
![](https://github.com/4arob-error404/Immagini/blob/main/macchinaRossa.png)
![](https://github.com/4arob-error404/Immagini/blob/main/polizia.png)
![](https://github.com/4arob-error404/Immagini/blob/main/Taxi.png)

But before playing you have to choose the settings, so we have created a menu.

![](https://github.com/4arob-error404/Immagini/blob/main/menu.png)

You can choose two differents way to play: by using color detection or by using your keyboard arrows. You can also choose two differents difficulties: easy or hard, that change speed of the cars.
If you don't remember your best score, don't worry, there is a ranking, but you must have played at least five games to see it.

![](https://github.com/4arob-error404/Immagini/blob/main/classifica.png)

If you don't like our music it's not a problem, we don't get offended, but you can turn it off.

![](https://github.com/4arob-error404/Immagini/blob/main/muto.png)

Choose play to start our game, hope you enjoy it!

## Aims of the project
### Objectives and possible applications.
With our game you can train you're ability to balance. We have created it for people with physical problems like multiple sclerosis, but, in general, it can be used to help people with any other disease that weakens their balancing ability.
The game have been created also to do physical activity without getting bored.
When the cars get faster you also need some good reflexes that this game can help develop.
this game cannot defeat these diseases, but it can help those affected by them.

## The team
La Valle Nicolò: team leader, programmer of the game menu
Seimandi Alessandro: programmer of the game that use keyboard arrows
Alladio Michele: programmer of the game with color detection, github updater
Forneris Samuele: graphic, programmer of the game menu

## Technologies
### A friendly description of the used technologies
To create this game we have used Python: a programming language.
Python contains many libraries, including PyGame and OpenCV.
PyGame is a well known library used by python programmers to create video games.
We have used OpenCV, a library that uses PC camera, to do red color detection. We have used PyGame to take advantage of color detection and apply it in a practical way to a video game.

## The development of the project.
### description of the phases that led to the construction of the video game.
First of all we have developed red color detection. Once we have achieved the desired result we have applied it to a white square with PyGame. So, at this point, we were able to move the square left and right by moving a red object left and right.
After that we have drawn all the items we wanted to use to create the game like cars, bushes, writings and the street.
Then we replaced the white square with the player's car and put the road as the game background.
Later we managed to get the movement of all the elements like bushes and enemy cars.
At this point we managed the turbo with the related writings that this involved.
Lastly we managed the adaptation of the game according to the resolution of the computer on which it is run and we developed the game menu.

## What we have learned
### Description of the new skills and abilities
We learned how to use the OpenCV library.
We have increased the knowledge of the PyGame library, for example in importing sounds.
We learned how to create pixel art and manage its use in the PyGame library.

## FAQ 
### How time do this project taked to you?
Well, counting the division of tasks, it took us approximately 140 total working hours, so about 35 hours per person.
### It is difficult to create such a video game
Personally we did not find great difficulties, even if being able to adapt the dimensions and positions of all the elements for the different windows was not easy.

## How to install the game
### Install Python 
Go to this link https://www.python.org/downloads/ and download the last version.
if you can't download it correctly you can follow this tutorial
https://www.aranzulla.it/come-installare-python-1210886.html 
### Install OpenCV an PyGame
When python is downloaded go to the folder where your python is installed and search for a folder named Scripts (Python\Python39\Scripts). At this point you must copy the path, open your command prompt as amministrator and past the path copied. Now write those two commands:
python -m pip install pygame --user     To install PyGame and
pip install opencv-python               To install OpenCV
### Run our code
Download our game from our repository.
Go to the folder where you have downloaded our game and copy the path.
Open your command prompt and write Python (path of the game) StreetHighway.py.
Enjoy our game!