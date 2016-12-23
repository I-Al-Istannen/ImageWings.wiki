# The commands

**Index:**  
1. [Help]()  
2. [Edit]()  
3. [Equip]()  
4. [Generate Template]()  
5. [Reload]()  

## Help
This command shows you all other commands and their description.  
There are a few flags you can pass though:  
- `--page=<number>` ==> The help page
- `--entriesPerPage=<number>` ==> The entries per page
- `--depth=<number>` ==> The depth of nodes to show. This means how many levels of children should be shown
- `--search=<word>` ==> Filters the help for the given word
- `--regex=<pattern without spaces>` ==> Filters the help using a regular expression.

## Edit
This allows you to edit wings in-game!  
The arguments are `/imagewings edit <WingMeta name>`. The `<WingMeta name>` is the name of the `*.wingMeta` file in the images folder. You can tabcomplete though, so don't worry!

After you entered that command, an amorstand will spawn at your position facing `SOUTH`. It wears your head, so you should be able to tell that yourself.  

### Usage
You can scroll in your hotbar, to change what you edit.  
Clicking performs an action:  
- *Left click*  
Decreases the value  
- *Right click*  
Increases the value  
- *Shifting*  
Makes the intervals finer.  

**Please note:**  
For the right click to register, you will need an item in your hand.  

After the wing looks like you want it to, you need to save it.  
Do this by typing `/imageWings edit <save|discard>`. You can probably tell what save and discard mean.

## Limitations
- Animated wings will only show their first frame.  
- You need items in all of your hotbar slots.