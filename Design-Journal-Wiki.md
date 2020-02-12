# Design journal for my prototype 1 - 04/02/2020
### Pre-Playtesting

## Concept and execution behind prototype 2
For this week, I decided to go for a 2D game platformer. I was heavily inspired by games that require repetitive motions like Flappy Bird (with simple click click mechanics). 

[Update: I forgot to include the following]

My game is Called "Avoid Anything that is the Same Colour as You". 
You start out as a red blobby character that has to avoid red obstacles. 

The potential extension of my prototype was that there would be interactive colour bucket that would change your own color and with this color change mechanic, the player would have to navigate the level and avoid the colour that is the same as itself. 

## Design questions 

In this prototype, my design question is "Can players feel a sense of challenge/frustration despite the use of simple mechanics". 

I'm inquiring if one can be stimulated when faced with a repetitive and simple mechanic (or if they will end up feeling bored). 

## Questions for the playtester this week

* How do you feel about the controls?

* How do you think the controls affect your progress?

* Do you feel a sense of challenge/frustration?

## Notes from Playtesting
This week, I took a different approach and gathered insight through questions directly rather than having my peers fill out a form.

* A common observation that my peers noticed was the similarity in jump mechanic with Flappy Bird, which indicated to me right away that by a social cultural reference, they understood that the jump is infinite and that they have to avoid certain obstacles while using that jump. Many figured out right away that you could "float" and avoid most of the obstacles by sticking to the upper ceiling. It was suggested to either make the ceiling a Permadeath feature to avoid such a behaviour or to make the ceiling part of the gameplay (have the colors change to the ceiling colour or vice-versa).  

* Despite having a ground plane that players can travel on, the playtesters chose to utilize the jump rather than walking. There was a mention of the player needing to learn and adapt to the timing of the jump in order to use it to their advantage, which presents in itself a challenge for the player. 


* Controls overall are smooth and respond as expected. There was feedback on how the jump is well balanced to give a "floaty" feeling, but also high enough to challenge the player to gauge the distance between themselves and the obstacles floating in space. It was proposed to make the horizontal speed faster for the gameplay to be more high action, but if I intend to go with the color changing puzzle platformer direction, it can remain more relaxing. 

* Players could also get stuck to the platformer's side due to the colliders. This was deemed a rather clunky/wonky controls. Although it is a bug, it could be use as a feature. 

* In terms of aesthetics and visual cues, rather than stretching the prefabs for my obstacles, have multiple instances of it. Additionally, the major issue was to have the collider match exactly the rounded square shape of the obstacles. Ensure that in the future, the colliders matches the exact shape of the obstacles. 

* Character animation was not working properly, but it was suggested that if this happens to be so, maybe have a funny pose (like T-pose) instead. 

* Obstacles could potentially move in the future as well as change colours, this would provide a more immersive gameplay. I was reminded of people who might be colourblind playing my prototype, so perhaps in other for it to be more inclusive, I might potentially choose colours that would allow colourblind people to play it as well. 

* Playtesters were challenged/frustrated or saw the potential of this game being challenging despite the very simple mechanic of advancing and infinite jumping. 

## Reflection on the result of the playtest

* Create obstacles spawning, moving around and changing colours. 

* Potentially have different level (with different level designs) to add puzzles and keep the interest of the player. 

* Code the actual changing colour mechanic of the player. 

Overall, this week's playtest answered my design question by confirming that yes, players can feel challenged in a game despite the simple controls and visual mechanics, depending on how the gameplay is set up. 
However, more mechanics might allow the game to be more immersive and increase the interest of the player. 