# Final  Iteration 

### Content
* [Iteration Goals](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Iter4#iteration-goals)
* [Documentation](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Iter4#documentation)
* [Meeting Summaries](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Iter4#last-meeting-summaries)
* [Process, Methods & Tools](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Iter4#process-methods--tools)
* [Tests](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Iter4#tests)



## Iteration Goals  
In This iteration our main focus will be on functional testing. The application and the web site as are now finished and are in need of full tests. On the admin side we will start a myriad of games in all kinds of situations in order to test the functionality, we will also stress test the app by using lots of phones on to play the game. On the admin side we will run a lot of games with parameters on the end line, testing to see what if any parameters could cause problems. Testing that the functions work and that parameters that arent allowed cannot be used.
Once tests are finished we will go over the code and make sure its clean of any unusable functions and of useless prints . 

As the project is now finished we will take the app and the site to production we will play the game with our friends to test the game in functional work.
Once we are finished we will send the application to the client and get feedback from them.


#### Screen shots

###### Player application photo :

Missions page
![Imgur](https://i.imgur.com/8hv7aTX.jpg)

About the mission location
![Imgur](https://i.imgur.com/6HRCLKX.jpg)

Types of missions:

![Imgur](https://i.imgur.com/0Hdcfk5.jpg)

![Imgur](https://i.imgur.com/vc4lcc4.jpg)

![Imgur](https://i.imgur.com/671bhtY.jpg)

###### Admin application photo :


Building teams page
![teams](https://i.imgur.com/lGgxGRZ.jpg)

The created teams
![created_teams](https://i.imgur.com/Vm4uu6s.jpg)

In game look of the teams
![Playing teams](https://i.imgur.com/9WOO0vL.jpg)

How to end the game
![end](https://i.imgur.com/i3eSBxr.jpg)

Firebase look of the teams
![Imgur](https://i.imgur.com/QOZqohy.jpg)

## Documentation

Relevant can be seen at the [product](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Product) page.

## Last Meeting Summaries

Before the last meeting with the representative Schlomo went to Yedidim and talked with the higher ups and CEO and showed them the progress we made and they were satisfied. 

Last Sunday on the 17 to June we held our last meeting and went over what has been done and tested and what else is needed to be worked before the last product.
The results of the meeting were mostly to make sure the app and the admin site were integrated as intended.
The admin site had some minor fixed needed to be done in order to work well with the app.

## Tests

### Application
1. Check that the app accepts only valid parameters.
2. Check that the app gets the right location when moving from GPS to Wifi.
3. Play a game and test that the mission indeed opens when the player is near the location.

### Admin site
1. Checks that only valid parameters are accepted.
2. Test that cannot enter pages that are locked while some flags are up.
3. Start a game by making teams and checking the app gets the correct data and a game is working.