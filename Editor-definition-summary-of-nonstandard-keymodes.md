**English | [Japanese](非標準キーのエディタ定義まとめ)**

- From the first screen, go to CONFIG -> Upload a file containing the following key definitions to use
- Change the "id" as needed.

## 5key (Both hands)
- Since ver 3.3.0 or later, it is possible to display the data by pressing `Ctrl` + `Q` from the editor itself, so it is not necessary to specify the data.
- Data saved with the following specification can be loaded in the standard format by appending `, order: [0, 1, 4, 2, 3]` after `, keyKind: "5"` in the saved data.

<details>
<summary>5key (Both hands)</summary>
```json
{
	"5_A": {
		"id": 101,
		"num": 5,
		"chars": ["D", "F", "G", "J", "K"],
		"keys": ["KeyD", "KeyF", "KeyG", "KeyJ", "KeyK"],
		"alternativeKeys": ["KeyS", "", "KeyH", "", "KeyL"],
		"noteNames": ["left_data", "down_data", "space_data", "up_data", "right_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRight_data"],
		"colorGroup": [0, 0, 2, 0, 0]
	},
}
```
</details>

## 11Wkey (Alternate display mode)
- Since ver 3.3.0 or later, it is possible to display the data by pressing `Ctrl` + `Q` from the editor itself, so it is not necessary to specify the data.
- Data saved with the following specification can be loaded in the standard format by appending `, order: [7, 0, 1, 2, 8, 3, 9, 4, 5, 6, 10]` after `, keyKind: "11W"` in the saved data.

<details>
<summary>11Wkey (Alternate display mode)</summary>
```json
{
	"11W_A": {
		"id": 102,
		"num": 11,
		"keys": ["Digit2", "KeyS", "KeyD", "KeyF", "KeyT", "KeyG", "KeyY", "KeyJ", "KeyK", "KeyL", "Digit0"],
		"chars": ["1", "S", "D", "F", "T", "G", "Y", "J", "K", "L", "0"],
		"alternativeKeys": ["Digit1", "", "", "", "", "KeyH", "", "", "", "", "Minus"],
		"noteNames": ["sleft_data", "left_data", "leftdia_data", "down_data", "sdown_data", "space_data", "sup_data", "up_data", "rightdia_data", "right_data", "sright_data"],
		"freezeNames": ["sfrzLeft_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "sfrzDown_data", "frzSpace_data", "sfrzUp_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzRight_data"],
		"colorGroup": [2, 0, 1, 0, 3, 2, 3, 0, 1, 0, 2]
	},
}
```
</details>

## 6key
```json
{
	"6": {
		"id": 600,
		"num": 6,
		"chars": ["J", "I", "K", "O", "L", "G"],
		"keys": ["KeyJ", "KeyI", "KeyK", "KeyO", "KeyL", "KeyG"],
		"alternativeKeys": ["KeyS", "KeyE", "KeyD", "KeyR", "KeyF", "KeyH"],
		"noteNames": ["left_data", "leftdia_data", "down_data", "rightdia_data", "right_data", "space_data"],
		"freezeNames": ["frzLeft_data", "frzLdia_data", "frzDown_data", "frzRdia_data", "frzRight_data", "frzSpace_data"],
		"colorGroup": [0, 1, 0, 1, 0, 2]
	},
}
```
## 8ikey
```json
{
	"8i": {
		"id": 800,
		"num": 8,
		"chars": ["A", "S", "D", "G", "J", "K", "I", "L"],
		"keys": ["KeyA", "KeyS", "KeyD", "KeyG", "KeyJ", "KeyK", "KeyI", "KeyL"],
		"alternativeKeys": ["KeyZ", "KeyX", "KeyC", "KeyH", "", "", "", ""],
		"noteNames": ["left_data", "leftdia_data", "down_data", "space_data", "up_data", "rightdia_data", "right_data", "sleft_data"],
		"freezeNames": ["frzLeft_data", "frzLdia_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzLeft_data"],
		"colorGroup": [0, 0, 0, 2, 1, 1, 1, 1]
	},
}
```
## 9dkey
```json
{
	"9d": {
		"id": 900,
		"num": 9,
		"keys": ["KeyS", "KeyD", "KeyF", "KeyT", "KeyY", "KeyU", "KeyJ", "KeyK", "KeyL"],
		"chars": ["S", "D", "F", "T", "Y", "U", "J", "K", "L"],
		"alternativeKeys": ["", "", "", "", "KeyH", "", "", "", ""],
		"noteNames": ["left_data", "down_data", "up_data", "right_data", "space_data", "sleft_data", "sdown_data", "sup_data", "sright_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data"],
		"colorGroup": [1, 1, 1, 0, 0, 0, 1, 1, 1]
	},
}
```
## 9vkey
```json
{
	"9v": {
		"id": 901,
		"num": 9,
		"chars": ["4", "R", "F", "V", "G", "N", "J", "I", "9"],
		"keys": ["Digit4", "KeyR", "KeyF", "KeyV", "KeyG", "KeyN", "KeyJ", "KeyI", "Digit9"],
		"alternativeKeys": ["", "", "", "", "KeyH", "", "", "", ""],
		"noteNames": ["left_data", "down_data", "up_data", "right_data", "space_data", "sleft_data", "sdown_data", "sup_data", "sright_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data"],
		"colorGroup": [1, 1, 0, 0, 2, 0, 0, 1, 1]
	},
}
```
## 10key
```json
{
	"10": {
		"id": 1000,
		"num": 10,
		"chars": ["S", "D", "E", "F", "G", "J", "K", "I", "L", ";"],
		"keys": ["KeyS", "KeyD", "KeyE", "KeyF", "KeyG", "KeyJ", "KeyK", "KeyI", "KeyL", "Semicolon"],
		"alternativeKeys": ["", "", "KeyR", "", "KeyH", "", "", "KeyO", "", ""],
		"noteNames": ["left_data", "down_data", "up_data", "right_data", "space_data", "sleft_data", "sdown_data", "sup_data", "sright_data", "sspace_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data", "sfrzSpace_data"],
		"colorGroup": [0, 0, 0, 0, 2, 1, 1, 1, 1, 2]
	},
}
```
## 10Akey
```json
{
    "10A": {
        "id": 1001,
        "num": 10,
        "chars": ["S", "D", "F", "G", "J", "K", "L", "W", "I", "O"],
        "keys": ["KeyS", "KeyD", "KeyF", "KeyG", "KeyJ", "KeyK", "KeyL", "KeyW", "KeyI", "KeyO"],
        "alternativeKeys": ["", "", "", "KeyH", "", "", "", "KeyU", "", ""],
        "noteNames": [
            "left_data",
            "leftdia_data",
            "down_data",
            "space_data",
            "up_data",
            "rightdia_data",
            "right_data",
            "sleft_data",
            "sdown_data",
            "sright_data"
        ],
        "freezeNames": [
            "frzLeft_data",
            "frzLdia_data",
            "frzDown_data",
            "frzSpace_data",
            "frzUp_data",
            "frzRdia_data",
            "frzRight_data",
            "sfrzLeft_data",
            "sfrzDown_data",
            "sfrzRight_data"
        ],
        "colorGroup": [0, 1, 0, 2, 0, 1, 0, 3, 3, 3]
    }
}
```

## 11fkey
```json
{
	"11f": {
		"id": 1100,
		"num": 11,
		"keys": ["KeyS", "KeyE", "KeyD", "KeyR", "KeyF", "KeyG", "KeyJ", "KeyI", "KeyK", "KeyO", "KeyL"],
		"chars": ["S", "E", "D", "R", "F", "G", "J", "I", "K", "O", "L"],
		"alternativeKeys": ["", "", "", "", "", "KeyH", "", "", "", "", ""],
		"noteNames": ["left_data", "leftdia_data", "down_data", "space_data", "up_data", "rightdia_data", "right_data", "sleft_data", "sdown_data", "sup_data", "sright_data"],
		"freezeNames": ["frzLeft_data", "frzLdia_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data"],
		"colorGroup": [0, 1, 0, 1, 0, 2, 0, 1, 0, 1, 0]
	},
}
```
## 11jkey
```json
{
	"11j": {
		"id": 1101,
		"num": 11,
		"chars": ["A", "S", "D", "E", "F", "G", "J", "K", "I", "L", ";"],
		"keys": ["KeyA", "KeyS", "KeyD", "KeyE", "KeyF", "KeyG", "KeyJ", "KeyK", "KeyI", "KeyL", "Semicolon"],
		"alternativeKeys": ["", "", "", "KeyR", "", "KeyH", "", "", "KeyO", "", ""],
		"noteNames": ["gor_data", "left_data", "down_data", "up_data", "right_data", "space_data", "sleft_data", "sdown_data", "sup_data", "sright_data", "siyo_data"],
		"freezeNames": ["frzGor_data", "frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data", "sfrzIyo_data"],
		"colorGroup": [2, 0, 0, 0, 0, 2, 1, 1, 1, 1, 2]
	},
}
```
## 12ikey
```json
{
	"12i": {
		"id": 1200,
		"num": 12,
		"chars": ["F1", "F2", "F3", "F4", "F5", "F6", "F7", "F8", "F9", "F10", "F11", "F12"],
		"keys": ["F1", "F2", "F3", "F4", "F5", "F6", "F7", "F8", "F9", "F10", "F11", "F12"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["oni_data", "left_data", "leftdia_data", "down_data", "sleft_data", "sdown_data", "sup_data", "sright_data", "space_data", "up_data", "rightdia_data", "right_data"],
		"freezeNames": ["foni_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data", "frzSpace_data", "frzUp_data", "frzRdia_data", "frzRight_data"],
		"colorGroup": [1, 0, 1, 0, 2, 2, 2, 2, 0, 1, 0, 1]
	},
}
```
## 16key
```json
{
        "16": {
                "id": 1600,
                "num": 16,
                "chars": ["1", "5", "6", "7", "0", "W", "E", "R", "F", "T", "G", "Y", "H", "U", "I", "O"],
                "keys": ["Digit2", "Digit5", "Digit6", "Digit7", "Digit0", "KeyW", "KeyE", "KeyR", "KeyF", "KeyT", "KeyG", "KeyY", "KeyH", "KeyU", "KeyI", "KeyO"],
                "alternativeKeys": ["Digit1", "", "", "", "Minus", "", "", "", "", "", "", "", "", "", "", ""],
                "noteNames": ["sleft_data", "sdown_data", "space_data", "sup_data", "sright_data", "aleft_data", "adown_data", "aup_data", "gor_data", "aright_data", "oni_data", "left_data", "iyo_data", "down_data",  "up_data", "right_data"],
                "freezeNames": ["sfrzLeft_data", "sfrzDown_data", "frzSpace_data", "sfrzUp_data", "sfrzRight_data", "afrzLeft_data", "afrzDown_data", "afrzUp_data", "frzGor_data", "afrzRight_data", "foni_data", "frzLeft_data", "frzIyo_data", "frzDown_data", "frzUp_data", "frzRight_data"],
                "colorGroup": [3,2,3,2,3,0,1,0,3,0,3,0,3,0,1,0]
        }
}
```
## 18key
```json
{
	"18": {
		"id": 1800,
		"num": 18,
		"chars": ["W", "E", "3", "R", "G", "U", "I", "8", "O", "S", "D", "F", "Z", "X", "C", "J", "K", "L"],
		"keys": ["KeyW", "KeyE", "Digit3", "KeyR", "KeyG", "KeyU", "KeyI", "Digit8", "KeyO", "KeyS", "KeyD", "KeyF", "KeyZ", "KeyX", "KeyC", "KeyJ", "KeyK", "KeyL"],
		"alternativeKeys": ["", "", "Digit4", "", "KeyH", "", "", "Digit9", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["sleft_data", "sdown_data", "sup_data", "sright_data", "space_data", "aleft_data", "adown_data", "aup_data", "aright_data", "left_data", "leftdia_data", "down_data", "gor_data", "oni_data", "iyo_data", "up_data", "rightdia_data", "right_data"],
		"freezeNames": ["sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data", "frzSpace_data", "afrzLeft_data", "afrzDown_data", "afrzUp_data", "afrzRight_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "frzGor_data", "foni_data", "frzIyo_data", "frzUp_data", "frzRdia_data", "frzRight_data"],
		"colorGroup": [3, 3, 3, 3, 2, 3, 3, 3, 3, 0, 1, 0, 2, 2, 2, 0, 1, 0]
	},
}
```

## 20key

```json
{
	"20": {
		"id": 2000,
		"num": 20,
		"keys": ["KeyW", "KeyE", "Digit3", "KeyR", "KeyG", "KeyN", "KeyJ", "KeyM", "KeyK", "Comma", "KeyL", "Period", "KeyU", "KeyI", "Digit8", "KeyO", "KeyZ", "KeyX", "KeyC", "KeyV"],
		"alternativeKeys": ["", "", "Digit4", "", "KeyH", "", "", "", "", "", "", "", "", "", "Digit9", "", "", "", "", "" ],
		"noteNames": ["aleft_data", "adown_data", "aup_data", "aright_data", "oni_data", "left_data", "leftdia_data", "down_data", "space_data", "up_data", "rightdia_data", "right_data", "sleft_data", "sdown_data","sup_data", "sright_data", "bleft_data", "bdown_data","bup_data", "bright_data"],
		"freezeNames": ["afrzLeft_data", "afrzDown_data", "afrzUp_data", "afrzRight_data", "foni_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzLeft_data", "sfrzDown_data","sfrzUp_data", "sfrzRight_data", "bfrzLeft_data", "bfrzDown_data","bfrzUp_data", "bfrzRight_data"],
		"colorGroup": [3, 3, 3, 3, 2, 0, 1, 0, 1, 0, 1, 0, 2, 2, 2 ,2, 3, 3, 3, 3]
	}
}
```
## 21ikey
```json
{
	"21i": {
		"id": 2100,
		"num": 21,
		"chars": ["A", "S", "D", "F", "G", "J", "K", "L", "+", "F1", "F2", "F3", "F4", "F5", "F6", "F7", "F8", "F9", "F10", "F11", "F12"],
		"keys": ["KeyA", "KeyS", "KeyD", "KeyF", "KeyG", "KeyJ", "KeyK", "KeyL", "Semicolon", "F1", "F2", "F3", "F4", "F5", "F6", "F7", "F8", "F9", "F10", "F11", "F12"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["left_data", "down_data", "up_data", "right_data", "space_data", "sleft_data", "sdown_data", "sup_data", "sright_data", "f1key_data", "f2key_data", "f3key_data", "f4key_data", "f5key_data", "f6key_data", "f7key_data", "f8key_data", "f9key_data", "f10key_data", "f11key_data", "f12key_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data", "sfrzLeft_data", "sfrzDown_data", "sfrzUp_data", "sfrzRight_data", "frzF1key_data", "frzF2key_data", "frzF3key_data", "frzF4key_data", "frzF5key_data", "frzF6key_data", "frzF7key_data", "frzF8key_data", "frzF9key_data", "frzF10key_data", "frzF11key_data", "frzF12key_data"],
		"colorGroup": [0, 0, 0, 0, 2, 1, 1, 1, 1, 3, 3, 3, 3, 2, 2, 2, 2, 3, 3, 3, 3]
	},
}
```
## himsiyauz key
```json
{
        "himsiyauz": {
                "id": 902,
                "num": 9,
                "chars": ["1", "A", "Z", "S", "Y", "U", "I", "H", "M"],
                "keys": ["Digit1", "KeyA", "KeyZ", "KeyS", "KeyY", "KeyU", "KeyI", "KeyH", "KeyM"],
                "alternativeKeys": ["", "", "", "", "", "", "", "", ""],
                "noteNames": ["1x_data", "ax_data", "zx_data", "sx_data", "yx_data", "ux_data", "ix_data", "hx_data", "mx_data"],
                "freezeNames": ["frz1x_data", "frzAx_data", "frzZx_data", "frzSx_data", "frzYx_data", "frzUx_data", "frzIx_data", "frzHx_data", "frzMx_data"],
                "colorGroup": [2, 1, 0, 1, 3, 3, 3, 1, 0],
		"orderGroups": [[0, 1, 2, 3, 4, 7, 5, 8, 6]]
        }
}
```
## 27kkey (Kirizma)
```json
{
	"27k": {
		"id": 2700,
		"num": 27,
		"chars": ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z", "0"],
		"keys": ["KeyA", "Comma", "KeyC", "KeyD", "KeyE", "KeyF", "KeyG", "KeyH", "KeyI", "KeyJ", "KeyK", "KeyL", "KeyM", "KeyN", "KeyO", "KeyP", "KeyQ", "KeyR", "KeyS", "KeyT", "KeyU", "KeyV", "KeyW", "KeyX", "KeyY", "KeyZ", "Numpad0"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["keyA_data", "keyB_data", "keyC_data", "keyD_data", "keyE_data", "keyF_data", "keyG_data", "keyH_data", "keyI_data", "keyJ_data", "keyK_data", "keyL_data", "keyM_data", "keyN_data", "keyO_data", "keyP_data", "keyQ_data", "keyR_data", "keyS_data", "keyT_data", "keyU_data", "keyV_data", "keyW_data", "keyX_data", "keyY_data", "keyZ_data", "space_data"],
		"freezeNames": ["frzKeyA_data", "frzKeyB_data", "frzKeyC_data", "frzKeyD_data", "frzKeyE_data", "frzKeyF_data", "frzKeyG_data", "frzKeyH_data", "frzKeyI_data", "frzKeyJ_data", "frzKeyK_data", "frzKeyL_data", "frzKeyM_data", "frzKeyN_data", "frzKeyO_data", "frzKeyP_data", "frzKeyQ_data", "frzKeyR_data", "frzKeyS_data", "frzKeyT_data", "frzKeyU_data", "frzKeyV_data", "frzKeyW_data", "frzKeyX_data", "frzKeyY_data", "frzKeyZ_data", "frzSpace_data"],
		"colorGroup": [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 2]
	},
}
```
## 31kkey (Kirizma + DanOni)
```json
{
	"31k": {
		"id": 3100,
		"num": 31,
		"chars": ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z", "4", "5", "8", "6", "0"],
		"keys": ["KeyA", "Comma", "KeyC", "KeyD", "KeyE", "KeyF", "KeyG", "KeyH", "KeyI", "KeyJ", "KeyK", "KeyL", "KeyM", "KeyN", "KeyO", "KeyP", "KeyQ", "KeyR", "KeyS", "KeyT", "KeyU", "KeyV", "KeyW", "KeyX", "KeyY", "KeyZ", "Numpad4", "Numpad5", "Numpad8", "Numpad6", "Numpad0"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["keyA_data", "keyB_data", "keyC_data", "keyD_data", "keyE_data", "keyF_data", "keyG_data", "keyH_data", "keyI_data", "keyJ_data", "keyK_data", "keyL_data", "keyM_data", "keyN_data", "keyO_data", "keyP_data", "keyQ_data", "keyR_data", "keyS_data", "keyT_data", "keyU_data", "keyV_data", "keyW_data", "keyX_data", "keyY_data", "keyZ_data", "left_data", "down_data", "up_data", "right_data", "space_data"],
		"freezeNames": ["frzKeyA_data", "frzKeyB_data", "frzKeyC_data", "frzKeyD_data", "frzKeyE_data", "frzKeyF_data", "frzKeyG_data", "frzKeyH_data", "frzKeyI_data", "frzKeyJ_data", "frzKeyK_data", "frzKeyL_data", "frzKeyM_data", "frzKeyN_data", "frzKeyO_data", "frzKeyP_data", "frzKeyQ_data", "frzKeyR_data", "frzKeyS_data", "frzKeyT_data", "frzKeyU_data", "frzKeyV_data", "frzKeyW_data", "frzKeyX_data", "frzKeyY_data", "frzKeyZ_data", "frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data"],
		"colorGroup": [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 3, 3, 3, 3, 2]
	},
}
```
## 47kkey (Kirizma)
```json
{
	"47k": {
		"id": 4700,
		"num": 47,
		"chars": ["あ", "い", "う", "え", "お", "か", "き", "く", "7", "9", "さ", "し", "す", "せ", "そ", "た", "ち", "つ", "て", "と", "な", "に", "ぬ", "ね", "の", "は", "ひ", "ふ", "へ", "ほ", "ま", "み", "む", "め", "も", "や", "ゆ", "よ", "ら", "り", "る", "れ", "ろ", "わ", "1", "ん", "0"],
		"keys": ["Digit3", "KeyE", "Digit4", "Digit5", "Digit6", "KeyT", "KeyG", "KeyH", "Numpad7", "Numpad9", "KeyX", "KeyD", "KeyR", "KeyP", "KeyC", "KeyQ", "KeyA", "KeyZ", "KeyW", "KeyS", "KeyU", "KeyI", "Digit1", "Comma", "KeyK", "KeyF", "KeyV", "Digit2", "Equal", "Minus", "KeyJ", "KeyN", "Backslash", "Slash", "KeyM", "Digit7", "Digit8", "Digit9", "KeyO", "KeyL", "Period", "Semicolon", "IntlRo", "Digit0", "Numpad1", "KeyY", "Numpad0"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["keyA_data", "keyI_data", "keyU_data", "keyE_data", "keyO_data", "keyKA_data", "keyKI_data", "keyKU_data", "keyKE_data", "keyKO_data", "keySA_data", "keySI_data", "keySU_data", "keySE_data", "keySO_data", "keyTA_data", "keyTI_data", "keyTU_data", "keyTE_data", "keyTO_data", "keyNA_data", "keyNI_data", "keyNU_data", "keyNE_data", "keyNO_data", "keyHA_data", "keyHI_data", "keyHU_data", "keyHE_data", "keyHO_data", "keyMA_data", "keyMI_data", "keyMU_data", "keyME_data", "keyMO_data", "keyYA_data", "keyYU_data", "keyYO_data", "keyRA_data", "keyRI_data", "keyRU_data", "keyRE_data", "keyRO_data", "keyWA_data", "keyWO_data", "keyNN_data", "space_data"],
		"freezeNames": ["frzKeyA_data", "frzKeyI_data", "frzKeyU_data", "frzKeyE_data", "frzKeyO_data", "frzKeyKA_data", "frzKeyKI_data", "frzKeyKU_data", "frzKeyKE_data", "frzKeyKO_data", "frzKeySA_data", "frzKeySI_data", "frzKeySU_data", "frzKeySE_data", "frzKeySO_data", "frzKeyTA_data", "frzKeyTI_data", "frzKeyTU_data", "frzKeyTE_data", "frzKeyTO_data", "frzKeyNA_data", "frzKeyNI_data", "frzKeyNU_data", "frzKeyNE_data", "frzKeyNO_data", "frzKeyHA_data", "frzKeyHI_data", "frzKeyHU_data", "frzKeyHE_data", "frzKeyHO_data", "frzKeyMA_data", "frzKeyMI_data", "frzKeyMU_data", "frzKeyME_data", "frzKeyMO_data", "frzKeyYA_data", "frzKeyYU_data", "frzKeyYO_data", "frzKeyRA_data", "frzKeyRI_data", "frzKeyRU_data", "frzKeyRE_data", "frzKeyRO_data", "frzKeyWA_data", "frzKeyWO_data", "frzKeyNN_data", "frzSpace_data"],
		"colorGroup": [3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 2]
	},
}
```
## 51kkey (Kirizma + DanOni)
```json
{
	"51k": {
		"id": 5100,
		"num": 51,
		"chars": ["あ", "い", "う", "え", "お", "か", "き", "く", "7", "9", "さ", "し", "す", "せ", "そ", "た", "ち", "つ", "て", "と", "な", "に", "ぬ", "ね", "の", "は", "ひ", "ふ", "へ", "ほ", "ま", "み", "む", "め", "も", "や", "ゆ", "よ", "ら", "り", "る", "れ", "ろ", "わ", "1", "ん", "4", "5", "8", "6", "0"],
		"keys": ["Digit3", "KeyE", "Digit4", "Digit5", "Digit6", "KeyT", "KeyG", "KeyH", "Numpad7", "Numpad9", "KeyX", "KeyD", "KeyR", "KeyP", "KeyC", "KeyQ", "KeyA", "KeyZ", "KeyW", "KeyS", "KeyU", "KeyI", "Digit1", "Comma", "KeyK", "KeyF", "KeyV", "Digit2", "Equal", "Minus", "KeyJ", "KeyN", "Backslash", "Slash", "KeyM", "Digit7", "Digit8", "Digit9", "KeyO", "KeyL", "Period", "Semicolon", "IntlRo", "Digit0", "Numpad1", "KeyY", "Numpad4", "Numpad5", "Numpad8", "Numpad6", "Numpad0"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["keyA_data", "keyI_data", "keyU_data", "keyE_data", "keyO_data", "keyKA_data", "keyKI_data", "keyKU_data", "keyKE_data", "keyKO_data", "keySA_data", "keySI_data", "keySU_data", "keySE_data", "keySO_data", "keyTA_data", "keyTI_data", "keyTU_data", "keyTE_data", "keyTO_data", "keyNA_data", "keyNI_data", "keyNU_data", "keyNE_data", "keyNO_data", "keyHA_data", "keyHI_data", "keyHU_data", "keyHE_data", "keyHO_data", "keyMA_data", "keyMI_data", "keyMU_data", "keyME_data", "keyMO_data", "keyYA_data", "keyYU_data", "keyYO_data", "keyRA_data", "keyRI_data", "keyRU_data", "keyRE_data", "keyRO_data", "keyWA_data", "keyWO_data", "keyNN_data", "left_data", "down_data", "up_data", "right_data", "space_data"],
		"freezeNames": ["frzKeyA_data", "frzKeyI_data", "frzKeyU_data", "frzKeyE_data", "frzKeyO_data", "frzKeyKA_data", "frzKeyKI_data", "frzKeyKU_data", "frzKeyKE_data", "frzKeyKO_data", "frzKeySA_data", "frzKeySI_data", "frzKeySU_data", "frzKeySE_data", "frzKeySO_data", "frzKeyTA_data", "frzKeyTI_data", "frzKeyTU_data", "frzKeyTE_data", "frzKeyTO_data", "frzKeyNA_data", "frzKeyNI_data", "frzKeyNU_data", "frzKeyNE_data", "frzKeyNO_data", "frzKeyHA_data", "frzKeyHI_data", "frzKeyHU_data", "frzKeyHE_data", "frzKeyHO_data", "frzKeyMA_data", "frzKeyMI_data", "frzKeyMU_data", "frzKeyME_data", "frzKeyMO_data", "frzKeyYA_data", "frzKeyYU_data", "frzKeyYO_data", "frzKeyRA_data", "frzKeyRI_data", "frzKeyRU_data", "frzKeyRE_data", "frzKeyRO_data", "frzKeyWA_data", "frzKeyWO_data", "frzKeyNN_data", "frzLeft_data", "frzDown_data", "frzUp_data", "frzRight_data", "frzSpace_data"],
		"colorGroup": [3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 3, 1, 0, 1, 0, 3, 1, 0, 2, 2, 2, 2, 3]
	},
}
```

## 18pkey(Punching◇Panels)

```json
{
	"18p": {
		"id": 118,
		"num": 18,
		"chars": ["7", "8", "9", "0", "-", "U", "I", "O", "P", "J", "K", "L", "+", "N", "M", "<", ">", "/"],
		"keys": ["Digit7", "Digit8", "Digit9", "Digit0", "Minus", "KeyU", "KeyI", "KeyO", "KeyP", "KeyJ", "KeyK", "KeyL", "Semicolon", "KeyN", "KeyM", "Comma", "Period", "Slash"],
		"alternativeKeys": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
		"noteNames": ["aa_data", "ab_data", "ac_data", "ad_data", "ae_data", "ba_data", "bb_data", "bc_data", "bd_data", "ca_data", "cb_data", "cc_data", "cd_data", "da_data", "db_data", "dc_data", "dd_data", "de_data"],
		"freezeNames": ["frzAa_data", "frzAb_data", "frzAc_data", "frzAd_data", "frzAe_data", "frzBa_data", "frzBb_data", "frzBc_data", "frzBd_data", "frzCa_data", "frzCb_data", "frzCc_data", "frzCd_data", "frzDa_data", "frzDb_data", "frzDc_data", "frzDd_data", "frzDe_data"],
		"colorGroup": [3, 3, 2, 3, 3, 0, 0, 0, 0, 1, 1, 1, 1, 3, 3, 2, 3, 3]
	},
}
```