**English | [Japanese](カスタムキー定義ファイルの仕様)**

- For an example entry, see [Editor definition summary of non-standard keymodes](./Editor-definition-summary-of-nonstandard-keymodes).  
It is in [JSON](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON) format and contains the following properties for key names (e.g., 11f), etc. object containing the following properties for the key name (e.g., e.g., 11f), etc.

|Property name|Data type|Required|Description|
|--|--|--|--|
|id|Number|○|Identifier. Used for sorting in the input screen. Avoid duplicate values.|
|num|Number(Integer)|○|Number of keys used in keymode|
|keys|Array(String)|○|List of [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) keys used for input|
|chars|Array(String)||List of characters to be displayed at the bottom of the editor|
|alternativeKeys|Array(String)|○|List of [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) alternate keys to use for input. Leave blank if not needed.|
|noteNames|Array(String)|○|List of names corresponding to normal arrows on data output|
|freezeNames|Array(String)|○|List of names corresponding to freeze-arrows at data output|
|colorGroup|Array(Number(0-3))|○|Color Patterns in editor cells (0:Red 1:Blue 2:Green: 3:Orange)|
