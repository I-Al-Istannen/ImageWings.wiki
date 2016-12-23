# The commands

**Index:**  
1. [Help](https://github.com/I-Al-Istannen/ImageWings/wiki/Commands#help)  
2. [Edit](https://github.com/I-Al-Istannen/ImageWings/wiki/Commands#edit)  
3. [Equip](https://github.com/I-Al-Istannen/ImageWings/wiki/Commands#equip)  
4. [Generate Template](https://github.com/I-Al-Istannen/ImageWings/wiki/Commands#generate-template)  
5. [Reload](https://github.com/I-Al-Istannen/ImageWings/wiki/Commands#reload)  

<br>
## Help
This command shows you all other commands and their description.  
There are a few flags you can pass though:  
- `--page=<number>` ==> The help page
- `--entriesPerPage=<number>` ==> The entries per page
- `--depth=<number>` ==> The depth of nodes to show. This means how many levels of children should be shown
- `--search=<word>` ==> Filters the help for the given word
- `--regex=<pattern without spaces>` ==> Filters the help using a regular expression.

<br>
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

### Limitations
- Animated wings will only show their first frame.  
- You need items in all of your hotbar slots.

<br>
## Equip
This opens a GUI which lets you equip the wings. Just click their icon in the inventory.  
The selected wing is displayed with an *enchanted* icon.  
If you click on the selected wing again, you will unequip it and it won't display any wing on you.

<br>
## Generate Template
This generates a template file, so you do not need to type all that boring stuff yourself.  

### Usage
`/imageWings generateTemplate <name>`  
The `name` will be the name of the generated `*.wingMeta` file in the `images` folder.  
You need to open it with some editor (Notepad, Notepad++, Sublime, Nano, whatever) and edit the things you want.

<br>
## Reload
This reloads all wings.

**Please note:**  
This will unequip the wings for *every online player*.