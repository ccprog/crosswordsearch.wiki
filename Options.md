To set the options described here, go to Settings -> Crosswordsearch and choose
the *Options* tab.

## Editing rights ##

This table is used to hook up the Worpress user roles to crossword editing rights.
For each role you can choose between three categories:

* *none* means users with that role may intereract the same way as casual page visitors.
  They may solve published riddles, design a new riddle, or work on the modification of an
  existing riddle, but they are not allowed to save the result of their development.
* *restricted* means users with that role may design new riddles on pages that display
  the app in **build** mode and with the **restricted** modifier set. They can save
  the result of their development, but it will not appear on other pages unless they
  are approved by a full editor.
* *full* means users with that role may design a new riddle, or work on the modification
  of an existing riddle. If they have been added to the editors of a **project**, they
  can save their work.  
  Full editors have access to the *Review riddles in projects* tab of the
  *Settings -> Crosswordsearch* page, but they will only see riddles in projects where
  they have been added to the editors. For those projects, they can preview riddles,
  delete them or approve pending riddles by restricted editors.

## Custom theming ##

It is possible to override the design for this plugin by placing a file
`crosswordsearch.css` into the base folder of the active theme. It will be loaded
directly after the default plugin CSS.

Since some dimension values for the crossword grid are used in computations during
drag operations, it might be necessary to adjust them to customizations. Therefore
the *Options* tab exposes the required values if it finds an active custom CSS file.

## Solution submissions ##

If crosswords are set up for solution submission, they can be processed by one of
the plugins listed. As soon as one of them is installed and active, you can check
the box next to their name:

* [Custom Logging Service](https://wordpress.org/plugins/custom-logging-service/) and
  [Simple History](https://wordpress.org/plugins/simple-history/) will then log all
  submissions.
* With [BadgeOS](https://wordpress.org/plugins/badgeos/) you can then publish riddles
  whos solution can be achievements.

Find detailed usage instructions [here](Solution-submissions).

Other plugins can subscribe to the sent in solutions through the
[API](Solution-submissions#submission-api).
