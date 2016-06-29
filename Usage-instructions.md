## Step 1: Set up projects ##

As Administatior, go to Settings -> Crosswordsearch and choose the *Assign 
projects and editors* tab. Each crossword belongs to a project, so you need at
least one project before you can set up posts for crossword design and solution.

All crosswords belonging to the same project can be designed in one place and are
subject to the same user management. They can (but must not) be published in one
game area for solving or distributed among multiple places.

Enter a project name and choose how you would like to set up default and maximum
difficulties for that project. If you leave the maximum difficulty at level 4,
you can choose every possible difficulty level for each crossword you design.

## Step 2: Assign editors ##

How you set up editors depends on the workflow you aim for when designing new riddles:

+ **Design new riddles yourself**  
  In the same tab, assign yourself as a *full project editor*.

+ **Or let trusted site users develop riddles**  
  In the same tab, assign users as *full project editors*. Editors may design a 
  new riddle, work on the modification of each existing riddle in the project and
  save their work without your interference. Additionally, they can review all
  crosswords and delete them.  
  If you miss a user in the list of potential editors, you might need to review
  the rights assigned to user roles. Choose the *Options* tab and look at the [table
  of editing rights](Options#editing-rights). Only users that belong to roles with
  **full** editing rights will be listed.

+ **Or invite development and moderate**  
  Which users might be able to design and submit crosswords depends on rights
  assignment. Choose the *Options* tab and look at the [table of editing
  rights](Options#editing-rights). All users that belong to the roles with
  **restricted** editing rights are authorized to send in their designs, there is no
  per-user permission.. If you are not happy with the coupling to standard Wordpress
  roles, you should consider introducing custom roles. There are plugins that deal
  with adding new roles and managing their capabilities.  
  All *full project editors* you assign to a project can act as moderators and
  review submitted designs. They may choose to publish or delete them.

## Step 3: Set up a design area ##

Crossword design for a project can be done on any page or post you choose. Add
the appropriate shortcode as described [here](Shortcodes#shortcode-usage-for-game-areas-that-build-new-crosswords)
to the post on its own line. Press the button *Create Crosswordsearch
shortcode* above the editor to open a wizzard that can help you with
creating the shortcode.

Your workflow might have a bearing on the way you publish the post. If you use
a public post, anyone visiting your site may try his/her hand at desinging a
crossword - but only the (restricted) editors you set up in step 2 will be able
to save anything. If you want to keep the design more private, publish only for
the roles the editors belong to - or even only for yourself as Adminsitrator.

## Step 4: Design crosswords ##

Go to your design area and be creative! By the way, it doesn't matter whether
you are logged in or not. If you are not logged in and try to save your
work, the popup form will ask you for your username and password. This will not
log you in.

## Step 5: Set up one or more solving areas ##

Again, crossword solving can be integrated with any page or post you choose. Add
the appropriate shortcode as described [here](Shortcodes#shortcode-usage-for-game-areas-in-which-crosswords-can-be-solved) to the post on its own line. Press the button *Create Crosswordsearch
shortcode* above the editor to open a wizzard that can help you with
creating the shortcode. You can combine all crosswords that belong
to a project in one place, or publish individual riddles per post.

## Step 6: Review existing riddles ##

Any assigned editor of a project may go to Settings -> Crosswordsearch and choose
the *Reviews* tab. There he/she may select a riddle in one of his/her projects and,
after checking the "Preview" box, see the design. You may choose to delete a riddle
here, or if you used the submission/review workflow, you can approve or delete
the new submissions shown in the right hand list. As long as they are listed on the
right, these riddles remain invisible to site visitors. Only riddles moved to the
list in the middle are applicable for inclusion in a solving area.

## Optional: Tweak your site ##

The *Options* tab under Settings -> Crosswordsearch has some additional options
to enhance the use of crosswords. Follow the links for details.

+ It is possible to [change the design](Options#custom-theming) of the game area.
+ It is possible to let users [submit solutions](Solution-submissions) for riddles.
  The plugin will not by itself process them in any way, but can integrate with
  other plugins that consume the submissions.
