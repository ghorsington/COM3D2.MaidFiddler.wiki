## About translations

In Maid Fiddler for COM3D2, translations are stored in [JSON files](https://en.wikipedia.org/wiki/JSON). This allows to group translations easier and makes it simpler to handle translations in code.

You can always take an example from [existing translation files](https://github.com/denikson/COM3D2.MaidFiddler/tree/master/GUI/translations) when creating new translations.

Next, some parts of the translation files are explained:

## General tips

* **DO NOT EDIT THE KEYS!** The keys are on the *left* side of the `:`. For instance, in
    
    ```json
    "key1": "banana",
    "key2": "apple"
    ```

    `key1` and `key2` are keys. Only edit the text on the right side! 

## `info` section

The very first section in the TL file is reserved for information about the game.  
An example of the section looks like this:

```json
"info": {
    "language" : "English",
    "version": "1.0",
    "authors": ["Geoffrey Horsington (@ghorsington)"]
}
```

* `language` is the display name that will be shown in Maid Fiddler GUI. **Required** in order to be shown in GUI.
* `version` is the version of the translations. Currently not used in GUI, but may be used in future.
* `authors` is an *array* of authors of the translation file. You can add more authors by separating them with a comma:
    
     ```json
     "authors": ["Geoffrey Horsington (@ghorsington)", "John Doe", "Jane Doe", "Some Guy"]
     ```

## `titles` section

`titles` is an array of subtitles that are shown in the window title.  
For example, setting the titles to the following value:

```json
"titles" : ["P H O T O  M O D E"]
```

will cause the GUI to show it as follows: 

![The title in the window top shows `P H O T O  M O D E`](https://github.com/denikson/COM3D2.MaidFiddler/raw/master/wiki/window_top.png)

You can add multiple titles, like:

```json
"titles": ["Title 1", "Title 2", "Title 3"]
```

In that case Maid Fiddler will choose a random title every time the GUI is restarted.

## `translation` section

The last section contains translations for all GUI elements.  
It is highly suggested to copy the section from the [English translation](https://raw.githubusercontent.com/denikson/COM3D2.MaidFiddler/master/GUI/translations/english.json) and edit it.

## Validating JSON

*It is important that the JSON file is valid!* If it is not, Maid Fiddler will not display it as a selectable language.

Use a [JSON validator](https://jsonlint.com/) to check that a JSON file is of valid form.

