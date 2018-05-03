For the sake of easier merging, it will be ideal to make your directory structures identical to the one that will be in place on the master branch. That structure is as follows.

(Note: Structure can change as we discover things about the game; this will be updated if so.)

<pre>
[Root Koikatsu Folder]
	/BepInEx
		/Translation
			/CharacterMaker
				CharacterMaker.txt
			/Downloader
				CardDownloader.txt
			/Global
				[Any global-stringed textfiles]
			/Images
				/CharaStudio
					[Scenes + Dump TXTs]
						[Dumped Scenes]
							[Dumped Graphics]
				/Koikatsu
					[Scenes + Dump TXTs]
						[Dumped Scenes]
							[Dumped Graphics]
			/Options
				[Options menu textfiles]
			/Scenario
				/[c* and op folders as appropriate]
					/00
						[*.csv]
			/Studio
				[Studio translation TXTs]
			/Uploader
				CardUploader.txt
</pre>