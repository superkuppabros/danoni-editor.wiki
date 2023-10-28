**English | [Japanese](譜面作成の流れ)**

# Overview of creating charts (Using Editor)
- Please see the next page for more information about the non-chart part of the program.
https://github.com/cwtickle/danoniplus-docs/wiki/HowtoMake

## 0. Default settings (scroll direction, original keymode settings)
- From the title screen -> `[CONFIG]`, set the direction of the time axis of the music score.
If you are familiar with the existing *DanOni* editor, you can set Direction:`[Downward]` to create a chart in a format similar to the traditional editor.

<img src="https://github.com/superkuppabros/danoni-editor/assets/44026291/169f5e9d-1487-46e2-9d16-22bc2cb362bf" width="50%">

## 1. Setting music file and keymodes, and loading previous chart
- On the title screen, drop the music file or (if resuming from the previous session) the saved data of the chart, select the keymodes, and press "START" to move to the editor screen.
- Press "LOAD" to use the key phrase for the online save.

\* When resuming from the middle of the session, the keymodes included in the saved data takes precedence.

<img src="https://github.com/superkuppabros/danoni-editor/assets/44026291/5b676cbb-6622-47cf-bdc4-fe4b8ca81e82" width="50%">

## 2. Timing of music notation using quarter-note interval notation
- Once you are on the editor screen, determine the following three values.

|Parameter||
|----|----|
|BlankFrame|Number of frames to start the music|
|StartNumber|Number of frames from the start of the piece to the first beat|
|BPM|Numerical value indicating the speed of the music|

- The "TEST" button copies the quarter-note interval notation to the clipboard.
You can reflect the chart in the actual piece and use it for timing by pasting this as chart data into HTML or a chart file.

<img src="https://github.com/superkuppabros/danoni-editor/assets/44026291/584caf00-1c45-43d8-ac17-014e4fd7a3af" width="50%">

## 3. Chart placement and preview
- When the timing is right, the notes are typed.
The key to type is determined by the keymodes and is done with the keyboard.
By pressing the "Enter" key, the music will be played and the musical arrangement can be checked. (Press "Enter" again to stop.)
- The input interval can be changed finely by pressing `ctrl`+ 1,2,3,4,5,6,7.
- Position changes can be operated with the `↑↓` and `←→` keys as well as the button transitions for the page.

## 4. Output chart
- Click "GO" button to copy the music data for *DanOni* to the clipboard.
You can reflect the chart in the actual piece by pasting this as chart data into HTML or a chart file.

## 5. Save chart data (save output)
- Pressing the "SAVE" button and then pressing "OK" without entering a key phrase will copy the music data created up to this point to the clipboard.
By saving this data as text data, you can create the chart from the beginning the next time you restart the program.
- Entering a key phrase allows you to save online.

\* Do not use passwords for other purposes in the key phrase.  
\* It is strongly recommended that saved data be saved locally as well, since data saved online may be lost due to phrase collisions or other administrative reasons.