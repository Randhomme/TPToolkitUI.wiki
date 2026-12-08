If you go to the `Strings` tab of the tool, you will be able to import the game strings, modify, and export the translated txt file as well as the game header files.

## Import game strings
To import game strings into the tool, click on `Import game strings`. The tool will ask you two things :
- The txt file corresponding to the language of your choice (for exemple `English_GameStrings.txt` located in the `Strings` folder by default).
- The game header files directory containing all the `.h` files (for exemple `Strings/GameDefines`)

## Modify game strings
The game strings are separated in two tabs : `Vanilla strings` and `Custom strings`. The reason is the game uses hardcoded numbers to retrieve some game strings, so the vanilla strings need to have specific numbers in the game header files. And by default, the game also uses some specific strings, like in the game screens. That's why the vanilla strings need to stay untouched.

Each strings are grouped by their game header file. Each string has an ID and a value (the translated text corresponding to the language file you chose).

You can follow the game's naming convention if you want to look like a pro :
- Game header files end with `_GameStrings`
- Strings ID start by `IDGS_` and are uppercase only

### Vanilla strings
You can't add, remove or reorder vanilla strings. You can't modify the string ID, you can only modify the translated text.

### Custom strings
You can add new game header files, and new strings inside them. You can modify the ID and the translation of each string as you want.  
If you add a game header file with the same name as a vanilla game header file, your new strings will be added at the end of the same game header file.  
If you add a string with an already existing ID, the translated text in the game will be the last translation of the ID available in the language file. And the first translated text will be overwritten by the second one when importing the game strings again in the tool.

## Merge translation
Merge a translation into the currently loaded translation by clicking the `Merge translation` button. This will replace existing translated IDs by the translated IDs from the selected translation txt file. All the string IDs will stay in place, only the translation text will be replaced.

This feature is very useful when adding strings, to quickly have your new strings in a new translation so the game doesn't crash when you change the laguage used in the game.

## Export translation
Export the translation file by clicking on the `Export translation` button. The tool will ask you where to save the txt file, and will export all the string IDs with their translated text.

The tool doesn't check for duplicates, because you can technically have the same string ID more than once, and the game will only use its last translated text.

## Export game header files
Export the game header files into a specified directory by clicking the `Export game header files` button. The tool will ask you to select a directory, and write all the header files.

The tool will create a header file for each section displayed in vanilla strings and custom strings. If a section is in both vanilla strings and custom strings, the custom strings IDs of the section will be added to the end of the same header file as the vanilla strings.

The tool doesn't check for duplicates, because an already defined string ID will simply overwrite its previous definition, resulting in one single string ID.

The tool will overwrite existing header files if needed, and will delete unused header files at the end of the export.