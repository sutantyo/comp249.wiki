http://github.com/sutantyo/comp249

**Checkpoint: contribution to shared timeline**

The workshop this week is mostly an introduction to the unit, and I do not expect you to have done any reading at all. Comp249 is mostly a self-study unit: there is only one 1-hour lecture each week because all the lectures are already on youtube, and to get the most out of these workshops, try to go through the lecture videos before each workshop.

The tasks this week require very little programming, but if you want you can also set up the environment that we are going to be using for the rest of the semester, namely Python3 and PyCharm.

## Task 1: Web Page Design

**Bad points:**
<!--- --->
1. No database used (there is some data replication)
2. No pagination (some pages can be very long)
3. No way to sort some of the data
3. The style needs a lot of work (colour choices, max-width, font, tables)
4. The front page is not very intuitive 
5. Each ship name is a gif
6. Clicking on a picture leads to another html page
7. Lots of broken links (http://irishwrecksonline.net/details/Chirripo150.htm, click on wreck list)
<!--- --->

**Good points:**
<!--- --->
1. Contains a huge amount of data about shipwrecks
2. Data is organised according to several categories (location, county, name, latest update)
3. We can search the whole website (using sitelevel)
4. Interactive map
<!--- --->

**Re-design**
<!--- --->
Some questions I would ask the site owner, if I were asked to redesign the website:
1. The webpage seems like a nightmare to maintain, can we use some sort of framework that automatically creates pages, or even better, a single page application?
2. Can we use a database to ensure data consistency?
3. Can we update the map (e.g. use google map overlay) and use latitude longitude. 
<!--- --->
<!--- https://www.youtube.com/watch?v=4T5KZFUw7Y8 --->
Demonstrations:
- http://glittershark.github.io/reactable/
- http://davidguttman.github.io/react-pivot/
- http://react-mega-man-robot-masters.herokuapp.com/ (may take a while to load since it is on heroku)

## Task 2 (Checkpoint): 

The checkpoint task is to create a html page that displays the web timeline and then making changes to it. 

Make a copy of [The Web Timeline Template](https://docs.google.com/spreadsheets/d/1g34B-uspTSAfN-POVs5HVc9B1FJA7FwX6mB8CLxTHNU/edit?usp=sharing).
Once you created your own copy, modify it to add more events to the timeline.

## Task 3:

If you are keen, and you haven't done this sort of stuff before, you can put your page online using github. 
I think this is the fastest free method to push a single static html page online (let me know if you know something faster!). Here is the steps that you need to do: 

1. Create a github account (if you don't already have one)
2. Create a repository called username.github.io (where username is your github username)
3. Install git (if you don't have it yet)
4. `git clone https://github.com/username/username.github.io.git`
5. Go inside `username.github.io.git` folder and add an `index.html` file
6. `git add index.html`
7. `git commit -m "first commit"`
8. `git push origin master`
9. go to username.github.io

You can find more information at https://pages.github.com/

## Extras:

1. Get started on PyCharm and bottle.py (http://bottlepy.org/bottle.py)
2. http://codingbat.com/python
3. HTML5 course on Lynda: https://www.lynda.com/HTML-tutorials/Welcome/182177/370804-4.html
4. https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f

## More links:

1. https://pudding.cool/2017/03/music-history/index.html
2. http://www.kosygina21.ru/ (from https://www.cssdesignawards.com/)
3. https://a-0.design/ (from https://www.cssdesignawards.com/)
4. https://www.crazyegg.com/blog/understanding-using-heatmaps-studies/

## Resources:

For webpage design: 
- https://htmlcolorcodes.com/color-names/
- http://www.csszengarden.com/
