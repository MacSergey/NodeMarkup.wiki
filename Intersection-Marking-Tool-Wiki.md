### Under Construction


Overview
* This mod allows you to quickly create road markings at intersections. It is for looks ONLY and WILL NOT tell your traffic where to go.
* Harmony 2.0 is a required dependency for the mod to work
* This tool can be disabled or unsubscribed at any time without breaking saved game
     * NOTE:  If the game is saved while the mod is not enabled in the Content Manager the new save will lose any and all intersection markings.  These are NOT recoverable EVEN IF the mod is reenabled for the new save at a later time. The only way to recover the markings would be to load a previously saved game that has the markings in it with the Intersection Marking Tool enabled in the Content Manager.
* The markings are procedural and will be automatically redrawn when you edit the intersection. 
* The markings are not considered objects by the game so there is no impact on Game Limits.

How Do I Open This?
* Open the Roads menu and press the unique button under the Road Toolbox on the left
* Use the default shortcut Ctrl + L (This is remappable if needed in the Options menu)
* After choosing your preferred method above highlight and click the intersection you want to mark. (Just like selecting road nodes in Move It!.) Once selected a menu will open

How Do I Close This?
* Right Clicking will back out of an individual intersection if clicked once.  This allows you to select another intersection without needing to reopen the tool each time. However right clicking a second time without selecting another intersection will exit the tool completely.
* Pressing the button while in the Roads menu will exit the tool completely 
* Pressing Escape while in the Roads menu will exit the tool and Roads menu both.

The Menu:
There are 3 tabs:
* Points
     * This shows all available marking points for the selected intersection. The marking end points are automatically detected based on the lanes of the road. 
* Lines
     * This shows all lines you have created at the selected intersection
* Templates
     * This shows all templates you have created and which templates you have set as defaults for the 4 different line styles

What’s Included:
•	Dashed line (default) 
•	Use the following shortcuts while creating a line if another option other than “Dashed” is wanted:
o	Solid (Shift + Click)
o	Double Dashed (Ctrl + Click) 
o	Double Solid (Shift + Ctrl + Click) 
•	ALL MARKING OPTIONS can be colored with either a color palette or RGBA (A is for the opacity/transparency of the color and a slider for it is included with the palette also.)
•	Double Dashed and Double Solid lines have additional Offset options
•	Double Dashed comes with additional options for dash length and spacing


How Do I….
Create a Line:  
o	Click a start point and click an end point. This will create a line (by default it will be the dashed line style).  (See the “What’s Included” section for further line options while creating.)  By default all lines are colored white and are dashed. The line style and color of each mark can be customized and configured in the Lines tab so don’t worry if you start off with all dashes the first time 
Adjust End Points to line up with the original road lines
o	Should you require precision, there is an “Offset” option for each end point.  To adjust this do one of the following:
	Select the point in the “Points” panel 
	Or press Shift while clicking the desired end point.
	Change the number in the offset by typing or using your middle mouse button to scroll numbers up or down.

Remove Markings:
o	NOTE:  Deletions cannot be undone

Delete Individual Markings:  
•	Click the start point of a line already created and click the end point it goes to.  Once it is connected the line outline will turn RED warning you it will be deleted once the end point is clicked. 
•	Or go to the Lines tab in the menu and click the X next to the line (there is no warning and cannot be undone)

Delete Markings from an Intersection:
•	Select the intersection
•	Press Ctrl + Shift + D

If you are really desperate to start over:
Delete all Markings From the Entire Map (Cannot be undone)
•	Go into the Options menu for Intersection Marking Tool
•	Select Delete markings from all intersections

Create a Template:
This is for those markings you want to use over and over again

•	Create a line
•	Set desired properties
•	Select “Save as Template” at the top.  You will be automatically be taken to the Template tab
•	Type in a name for your new template and hit Enter on your keyboard
o	NOTE: These can be edited at any time by going to the Template tab and clicking the Template you want to change. 

To Apply a Template
•	Create a line or click an already created line in the Lines tab
•	Click Apply Template at the top
•	Select desired template from drop down selection

Creating, Changing, and Deleting Default Templates
•	After creating a Template - Click “Set As Default” which will then put a star next to it in the left hand panel
•	To change a line style’s default template do one of the following
o	Click another template and click “Set As Default” – This will automatically remove the star from the previous template and add the star to the newly one selected
o	If the default line style is desired 
	Select current default template
	Click “Unset Default” at the top- This will remove the star from the current template and the original default line style will be used.
•	To delete a template – Click the X next to the Template name in the left hand panel of the Template tab (cannot be undone)

BIG NOTE:
•	Setting Default Templates does NOT change the creation default from the Dash to another line style; it changes the Line Style defaults in LOOKS only.  You can have as many templates as you want but only 1 default for each of the 4 Line Styles
o	Example:  
You have a template defaults setup as the following:  
	Dash = yellow
	Double Dash = dash space of 3
	Solid = black
	Double Solid = Orange
When using the shortcuts when creating lines at the beginning (Ctrl, Shift, and Ctrl + Shift) then above template defaults you set up would be used instead of the original defaults for how the lines will LOOK.
 
 
Wait there is more!
This is the complex part that is fun and exciting but you may need some rules to Add Rules (This may require some hands on practice :) )  

Adding Rules To Individual Lines
o	A single marking line can consist of several parts, or segments.  Each segment can be customized as its own individual line with its own style, color and offset (if an offset can be applied).

o	Rules can only be added where two lines intersect. If a line does not meet or intersect with a different line between its original start and end then no additional rules can be applied.

•	Once the above condition of intersecting lines is met you will see the "Add Rule" button appear in the right hand panel of the Lines tab (this will also apply to any lines the main line intersects with).  You will also be able to select the “From” and “To” fields in the first rule. 

•	To create additional rules simply click the "Add Rule" button and adjust the next rules properties. 

•	Clicking Add Rule multiple times will give you multiple windows in the same panel for the same line.

BIG NOTE:
If you have a line you wish to no longer use but it is needed because other lines are intersecting with it that have rules applied…  DO NOT DELETE IT!  This will delete all of your hard work for lines connected to it.

Instead, delete the RULES of the line you do not want to be seen in the Lines tab. You do this by pressing the X in the right hand corner for any and all rules even if there is only 1. Once the line does have rules and nothing but the “Add Rule” Button remains the line becomes invisible on the road but it will still be held as a placeholder in the left hand panel of the Lines tab.  The line can be highlighted on the road and should you choose to use the line again simply click "Add Rule" and set up the properties

Some FYI's about Rules:

•	"From" is the start of the customized segment. 

•	"To" is the end of the customized segment.   

•	When adding a rule the From and To fields are "Not Set" until you set them up where you want them 

•	Hovering your mouse over the From or To areas in the menu will show a small white dot on the road where the location of the From or To is located at on the line.

•	If a segment does not have a rule set up, no markings will appear.

•	Rules can overwrite other rules.  If your line suddenly switches to something you did not intend, check the From and To connections on your rules and adjust as necessary.

•	Clicking the "From" or "To" fields will cause all other the default line selectors to be removed from view.  The new view will show ONLY the points that can be selected for the RULE you currently have selected.  These show up as RED circles and are highlighted in white when they are hovered over before selecting them.  After one is clicked the default line selectors will reappear. If you do not want to click one of the "red circles" then right clicking once will exit back to the original line selector view also.




