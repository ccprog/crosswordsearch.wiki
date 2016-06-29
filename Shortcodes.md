While creating or editing a page or post, you will find a button *Create Crosswordsearch
shortcode* above the editor. Pressing it will open a wizzard that helps you with
creating the shortcode and then inserts it into the editor. You can also edit the shortcode
by hand if you follow the pattern described below. Exchange the project and riddle names
for the ones you defined.

## Shortcode usage for game areas that build new crosswords ##

Choose one of these variants to add a game area for developing new and editing existing
riddles that belong to the project `MyProject`. In every case, the app will present a dropdown
menu with commands for loading and saving crosswords. All saved riddles belonging to the
project can be loaded.

1. `[crosswordsearch mode="build" project="MyProject"]`  
    On page load, the riddle with the alphabetically first name is visible.

2. `[crosswordsearch mode="build" project="MyProject" name="MyFirstCrossword"]`  
    On page load, the crossword saved under the name `MyFirstCrossword` is visible.

3. `[crosswordsearch mode="build" project="MyProject" name=""]`  
    On page load, an empty new crossword is visible.

4. `[crosswordsearch mode="build" restricted="1" project="MyProject"]`  
    The menu has no entry for selecting other riddles, and on page load an empty new
    crossword is shown.  
    This is a game area where restricted editors can develop new riddles. They can work
    on a riddle as long as they stay on the page, but it will not be visible for
    anyone else.

## Shortcode usage for game areas in which crosswords can be solved ##

Choose one of these variants to add a game area for solving riddles that belong to the
project `MyProject`.

1. `[crosswordsearch mode="solve" project="MyProject"]`  
    All saved and approved riddles belonging to the project can be loaded through a menu.

2. `[crosswordsearch mode="solve" project="MyProject" name="MyFirstCrossword"]`  
    Only the crossword `MyFirstCrossword` is visible. No other crossword can be selected.

3. `[crosswordsearch mode="solve" project="MyProject" timer=0]`  
    A newly loaded crossword will be hidden until a "Start" button is hit. Then, the
    solving will be timed until the user has found all words. (combination with `name`
    attribute is possible.)

4. `[crosswordsearch mode="solve" project="MyProject" timer=60]`  
    After hitting the "Start" button, the timer will run backwards from 60 seconds
    (or whatever number greater than 0 is entered) to zero. After that, no
    more words can be marked. (combination with `name` attribute is possible.)

5. `[crosswordsearch mode="solve" project="MyProject" timer=0 submitting=1]`  
    At the end of a timed game, the user is given the opportunity to submit his (partial)
    result to the server. (`timer` attribute is needed, combination with `name`
    attribute is possible.)  
    If the results are sent in, the plugin will not by itself process them in any way.
    It will be the job of other plugins to consume the submissions.  
    Crosswordsearch comes with some plugins that can be used for this purpose out of
    the box and that are listed on the page *Settings -> Crosswordsearch -> Options*
    under the heading *Solution submissions*. Find detailed usage instructions
    [here](Solution-submissions).
