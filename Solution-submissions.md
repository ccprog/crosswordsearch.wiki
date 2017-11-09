Submission works only if you set up the crosswordsearch [shortcode](Shortcodes#shortcode-usage-for-game-areas-in-which-crosswords-can-be-solved) with attributes `timer=xxx
submitting=1`. (Choose your own timer setting.) Users are then given the oportunity
to submit their solutions. But these submissions will appear nowhere if you don't
have a plugin to process them.

If you want to use one of the predefined plugins to process the submissons,

* install and activate it,
* check its box on page *Settings -> Crosswordsearch -> Options* under the heading
  *Solution submissions*,
* follow these configuration instructions:

## [BadgeOS](https://wordpress.org/plugins/badgeos/) ##

You will find a menu entry *BadgeOS -> CRW Riddles*. To define an achievement, add a new
entry. In the editor, enter a crosswordsearch shortcode. Under *Earned by*, choose

* *Crosswordsearch Submission (Auto-accepted)* to accept all submissions as achievements
* *Crosswordsearch Submission (Reviewed)* to further filter the sent in submissions:
  * *Review Method: manually* will list the result in the submission queue for
    acceptance or rejection by an admin.
  * *Review Method: rule-based* will accept the result based on the rules listed below.

## [Custom Logging Service](https://wordpress.org/plugins/custom-logging-service/) ##

Go to the *Settings -> Custom Logging Service* page and set *Default minimum severity
filter on the log page* to "none". User submissions will then be logged.

You will find the log entries under *Dashboard -> Application logs*. To view only
Crosswordsearch log entries, choose category *Crosswordsearch submissions* in the lower table.

## [Simple History](https://wordpress.org/plugins/simple-history/) ##

You will find the log entries under *Dashboard -> Simple History*. To view only
Crosswordsearch log entries, click on *More options* and on the *All messages* field. You
will find an entry "Crosswordsearch - Solution submissions" there.

## Submission API ##

Developers wanting to write their own consumer solution can do so through 4 hooks the
plugin publishes on result submissions. In order of execution:

1. **Filter** `crw_submission_message`  
    Filters the message displayed when a user is prompted to submit his solution.
    It is added after after informing the user about his result.  
    Parameters:
    + `string $message='Do you want to submit your result?'`

2. **Filter** `crw_solution_permission`  
    Filters the permission to submit a solution. Return false to
    deny submission. This will be displayed as an error to the user.  
    Parameters:
    + `bool $permitted=true`
    + `WP_User $user` User object for submitter
    + `string $project` project solution relates to

3. **Action** `crw_solution_submitted`  
    Fires if a permitted solution for a crossword is submitted  
    Parameters:
    + `WP_User $user` User object for submitter
    + `array $submission` Submission details as
    ```
      array(
        'project',
        'name',
        'time',   //time needed for complete solution in seconds,
                  // includes one decimal place
        'solved', //number of found words
        'total'   //total number of words
     )
   ```

4. **Filter** `crw_solution_message`  
    Filters the message confirming that a solution has been registered.
    Defaults to no message.  
    Parameters:
    + `string $message=''`
    + `WP_User $user` User object for submitter
    + `array $submission` Submission details as
    ```
      array(
        'project',
        'name',
        'time',   //time needed for complete solution in seconds,
                  // includes one decimal place
        'solved', //number of found words
        'total'   //total number of words
     )
   ```

In addition, a standard log message can be formatted by calling

**Function** `string crw_log_text ( $submission )`  
Parameter:
+  `array $submission` Submission details in the format cited above

Returns: a localized string
> Solution submitted for crossword %1$s in project %2$s:  
> %1$s of %2$s words were found in %3$s seconds. **(or)**  
> All %1$s words were found in %2$s seconds.

