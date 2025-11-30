I'm not going to say much. I won't bore you with details.
After a long and arduous journey, at 1.5.6, I ran into this interesting library called ncurses, with he hopes of boosting my pet project's framerate. 
# Chapter 1: The Dawn of Hope, 2.x

After much failure, only getting 45 seconds per frame, I thought there HAD to be better ways. that's when an AI Helped me through NCurses, thinking that I could use it for the project's purposes. I created UniversalColorPallette to manage Ncurses's 256 color limitations, believinhg that I could reassign the colors on the pallette to the colors I've meticulously chosen. After much deliberation

# Chapter 2: The 2.x is Dead?!
After figuring out that the reason my sprite wasn't showing up was because of something to do with ncurses, I decided to run a quick test:
* has_colors() returned true
* can_change_colors() returned false

That was the smoking gun that proved ncurses was the problem.

# Chapter 3: 3.x: NYOOOM! 
Shortly after, we started floundering around trying to find a solution, until we arrived at what we have today: 3.0.7 >= 1 frame per second. 

LAST REVISION 27 NOV 2025