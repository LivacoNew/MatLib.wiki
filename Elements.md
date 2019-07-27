This is a list of all the functions you can use to create your UI.
Note that (most) of these functions return the element they create, so you can alter it yourself. If there is a * after the name of the function in the header, it means it doesn't not return anything.
<br>
<br>
## MatLib.Frame
Creates a frame.<br>
Usage: MatLib.Frame(xPos, yPos, width, height, titleText)
* xPos - The X Position of the frame. Set to -1 to center it.
* yPos - The Y Position of the frame. Set to -1 to center it.
* width - The width of the frame.
* height - The height of the frame.
* titleText - The text of the title.

Example: MatLib.Frame(-1, -1, 500, 200, "Example Frame")<br>
<br>

## MatLib.HeaderText
Creates a header. Just like MatLib.Text but bigger.<br>
Usage: MatLib.HeaderText(parent, xPos, yPos, text)
* parent - The parent of the text.
* xPos - The X Position of the text inside the parent.
* yPos - The Y Position of the text inside the parent.
* text- The text of the header.

Example: MatLib.HeaderText(examplePanel, 250, 250, "Owain has a big forehead")<br>
<br>

## MatLib.Text
Displays text.<br>
Usage: MatLib.Text(parent, xPos, yPos, text)
* parent - The parent of the text.
* xPos - The X Position of the text inside the parent.
* yPos - The Y Position of the text inside the parent.
* text- The text to display.

Example: MatLib.Text(examplePanel, 250, 250, "TheXnator is in denial about his xAdmin being worse than Owain's xAdmin.")<br>
<br>

## MatLib.Button
Creates a button.<br>
Usage: MatLib.Button(parent, xPos, yPos, width, height, text)
* parent - The parent of the button.
* xPos - The X Position of the button inside the parent.
* yPos - The Y Position of the button inside the parent.
* width - The width of the button.
* height - The height of the button.
* text - The text inside the button.

Example: MatLib.Button(examplePanel, 250, 250, 100, 50, "Yes, I agree TheXnator's gay.")<br>
<br>

## MatLib.ScrollPanel
Creates a ScrollPanel.<br>
Usage: MatLib.ScrollPanel(parent, xPos, yPos, width, height)
* parent - The parent of the button.
* xPos - The X Position of the scroll panel inside the parent.
* yPos - The Y Position of the scroll panel inside the parent.
* width - The width of the scroll panel.
* height - The height of the scroll panel.

Example: MatLib.ScrollPanel(examplePanel, 250, 250, 100, 50)<br>
<br>

## MatLib.ScrollItem
Creates a panel that fits into a ScrollPanel.<br>
Usage: MatLib.ScrollPanel(scrollPanel, height)
* scrollPanel - The scrollpanel to put the item into.
* height - The height of the item.

Example: MatLib.ScrollItem(exampleScrollPanel, 250)<br>
<br>

## MatLib.Switch
Creates a togglable switch, that returns True or False. Note this item isn't very good looking and needs a lot of work before I would suggest using it.<br>
Usage: MatLib.Switch(parent, xPos, yPos, width, height, defaultValue)
* parent - The parent of the Switch.
* xPos - The X Position of the Switch.
* yPos - The Y Position of the Switch.
* width - The width of the Switch.
* height - The height of the Switch.
* defaultValue - The default value of the Switch (true/false).

Example: MatLib.Switch(examplePanel, 250, 250, 100, 50, false)<br>
<br>

## MatLib.ComboBox
Creates a Combo Box (sometimes refered to as a DropDown).<br>
Usage: MatLib.ComboBox(parent, xPos, yPos, width, height, defaultValue, fields)
* parent - The parent of the Combo Box.
* xPos - The X Position of the Combo Box.
* yPos - The Y Position of the Combo Box.
* width - The width of the Combo Box.
* height - The height of the Combo Box.
* defaultValue - The default value of the Combo Box. It's recommended that this be one of the fields (see below).
* fields - A table of all the fields in the ComboBox, that the user can select from.

Example: MatLib.ComboBox(examplePanel, 250, 250, 100, 50, "Gay", {"Very Gay", "Gay", "Straight", "Gender Bender"})<br>
<br>

## MatLib.CheckBox
Creates a Check Box. Note this item isn't very good looking and needs a lot of work before I would suggest using it.<br>
Usage: MatLib.CheckBox(parent, xPos, yPos, width, height, defaultValue)
* parent - The parent of the Check Box.
* xPos - The X Position of the Check Box.
* yPos - The Y Position of the Check Box.
* width - The width of the Check Box.
* height - The height of the Check Box.
* defaultValue - The default value of the Check Box (true/false).

Example: MatLib.CheckBox(examplePanel, 250, 250, 50, 50, false)<br>
<br>

## MatLib.Notice *
Creates a small frame with a simple bit of text in it. Useful for small messages, like if the user hasn't inputted a value correctly.<br>
Usage: MatLib.Notice(title, text)
* title - The title of the frame.
* text - The text inside the notice.

Example: MatLib.Notice("Example Notice", "Owain has 2ft long legs.")<br>
<br>