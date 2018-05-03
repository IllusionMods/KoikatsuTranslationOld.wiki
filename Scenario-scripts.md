Scenario scripts are treated as a special case for the translation loader, as they have to be injected into the game as the game loads.

To allow injection of the scripts into the game to replace the ones for the dialogue, they have to be in a certain file/folder structure to emulate how they're stored in-game.

This generally follows the format of `scenario/{personality number}/00/` being the containing folder for that personality, and all the relevant scripts for that personality inside that folder.

An example .csv file would be located in `scenario/c-00/00/5.csv`.

Here's an (incomplete) list of what the personality numbers map to:
```
セクシーお姉さま 	  = 1
お嬢様            	  = 2
タカビー       	          = 3
小悪魔っ子         	  = 4
ミステリアス         	  = 5
電波             	  = 6
大和撫子          	  = 7
ボーイッシュ    	          = 8
純粋無垢な子供     	  = 9
アホの子           	  = 10
邪気眼           	  = 11
母性的お姉さん      	  = 12
姉御肌           	  = 13
コギャル           	  = 14
不良少女          	  = 15
野性的           	  = 16
意識高い系クール	          = 17
ひねくれ           	  = 18
不幸少女          	  = 19
文学少女          	  = 20
もじもじ           	  = 21
正統派ヒロイン      	  = 22
ミーハー  	  	  = 23
オタク少女          	  = 24
ヤンデレ           	  = 25
ダルい系           	  = 26
無口             	  = 27
意地っ張り         	  = 28
ロリババア          	  = 29
素直クール      	  	  = 30
```
-------

### Using commas and restricted characters

Since these are csv files, using a comma in text will break the script. These are the currently established escape characters to use if you want to use a restricted character:
```
\,	=>	,
\n	=>	[new line]
\\	=>	\
```

-----

### Figuring out what to ignore in the scripts

There is a lot of junk in the script files that you, as a translator, would only get in your way by making it not clear as to what to translate. The rule is: every line that has the number `16` in the third column is textual content to be translated.

For example:
![](https://a.safe.moe/sfqphjP.png)

-------

### Special tokens

There are special tokens that the game uses to insert the player's name, or another character's name. It's not currently known what they map to, but you need to be careful of them to not mangle them when translating.

Player tokens:
```
[P]
[P姓]
[P名]
[P名前]
[Pあだ名]
```

Other character tokens:
```
[H]
[H姓]
[H名]
[H名前]
[Hあだ名]
```

## Getting slightly technical

You need to save the .csv files as UTF-16 to be able to be loaded, and to protect against japanese/unicode characters being crunched.

The name `UTF-16` isn't consistent across all editors. For example, Notepad (in the save-as dialog) lists this as `Unicode`, while Notepad++ lists this as `UCS-2 LE` (under the `Encoding` menu tab)


