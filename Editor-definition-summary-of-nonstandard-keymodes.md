**English | [Japanese](非標準キーのエディタ定義まとめ)**

- From the first screen, go to CONFIG -> Upload a file containing the following key definitions to use
- Change the "id" as needed.

## 5key(Both hands)

```json
{
	"5": {
		"id": 1,
		"num": 5,
		"chars": ["D", "F", "G", "J", "K"],
		"keys": ["KeyD", "KeyF", "KeyG", "KeyJ", "KeyK"],
		"alternativeKeys": ["KeyS", "", "KeyH", "", "KeyL"],
		"noteNames": ["left_data", "down_data", "space_data", "up_data", "right_data"],
		"freezeNames": ["frzLeft_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRight_data"],
		"colorGroup": [0, 0, 2, 0, 0]
	}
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
		"noteNames": [
			"left_data",
			"down_data",
			"up_data",
			"right_data",
			"space_data",
			"sleft_data",
			"sdown_data",
			"sup_data",
			"sright_data"
		],
		"freezeNames": [
			"frzLeft_data",
			"frzDown_data",
			"frzUp_data",
			"frzRight_data",
			"frzSpace_data",
			"sfrzLeft_data",
			"sfrzDown_data",
			"sfrzUp_data",
			"sfrzRight_data"
		],
		"colorGroup": [1, 1, 1, 0, 0, 0, 1, 1, 1]
	}
}
```

## 11Wkey(Alternate display mode)
```json
{
	"11W": {
		"id": 10,
		"num": 11,
		"keys": ["Digit2", "KeyS", "KeyD", "KeyF", "KeyT", "KeyG", "KeyY", "KeyJ", "KeyK", "KeyL", "Digit0"],
		"chars": ["1", "S", "D", "F", "T", "G", "Y", "J", "K", "L", "0"],
		"alternativeKeys": ["Digit1", "", "", "", "", "KeyH", "", "", "", "", "Minus"],
		"noteNames": ["sleft_data", "left_data", "leftdia_data", "down_data", "sdown_data", "space_data", "sup_data", "up_data", "rightdia_data", "right_data", "sright_data"],
		"freezeNames": ["sfrzLeft_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "sfrzDown_data", "frzSpace_data", "sfrzUp_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzRight_data"],
		"colorGroup": [2, 0, 1, 0, 3, 2, 3, 0, 1, 0, 2]
	}
}
```

## 20key

```json
{
	"20": {
		"id": 21,
		"num": 20,
		"keys": ["KeyW", "KeyE", "Digit3", "KeyR", "KeyG", "KeyN", "KeyJ", "KeyM", "KeyK", "Comma", "KeyL", "Period", "KeyU", "KeyI", "Digit8", "KeyO", "KeyZ", "KeyX", "KeyC", "KeyV"],
		"alternativeKeys": ["", "", "Digit4", "", "KeyH", "", "", "", "", "", "", "", "", "", "Digit9", "", "", "", "", "" ],
		"noteNames": ["aleft_data", "adown_data", "aup_data", "aright_data", "oni_data", "left_data", "leftdia_data", "down_data", "space_data", "up_data", "rightdia_data", "right_data", "sleft_data", "sdown_data","sup_data", "sright_data", "bleft_data", "bdown_data","bup_data", "bright_data"],
		"freezeNames": ["afrzLeft_data", "afrzDown_data", "afrzUp_data", "afrzRight_data", "foni_data", "frzLeft_data", "frzLdia_data", "frzDown_data", "frzSpace_data", "frzUp_data", "frzRdia_data", "frzRight_data", "sfrzLeft_data", "sfrzDown_data","sfrzUp_data", "sfrzRight_data", "bfrzLeft_data", "bfrzDown_data","bfrzUp_data", "bfrzRight_data"],
		"colorGroup": [3, 3, 3, 3, 2, 0, 1, 0, 1, 0, 1, 0, 2, 2, 2 ,2, 3, 3, 3, 3]
	}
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
	}
}
```