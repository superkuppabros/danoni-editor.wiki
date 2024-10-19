**English | [Japanese](入出力で用いる譜面データ)**

## Output data format
- For the standard key, arrows, freeze-arrows, and velocity change data are output, as well as a special footer for editor recovery. The footer is described below.

|Footer name|Description|Sample|
|-|-|-|
|es_keyKind|keymode|7i|
|es_blankFrame|BlankFrame|200|
|es_label|Label list (Page by tempo change)|1,3|
|es_startNumber|Start Number by tempo change|350,800|
|es_bpm|BPM by tempo change|140,180|
|es_pageBlockNumber|Number of blocks on page|8,7|
|es_scoreNumber|Chart number|2|
|es_scorePrefix|Chart prefix|a|

## Data available as a save file
- The following data are currently available as save files
    - Save data output from this editor
    - Chart data output from this editor
    - Music data output by other editors with the above footer added
    - Chart data output by the editor in [Cross Walker](https://cw7.sakura.ne.jp/)

- Note that loading from data other than saved data may not load as intended (especially data containing fine notes such as 32nd notes and 48th notes).