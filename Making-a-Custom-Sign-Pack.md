**NOTE:** This page is still under construction and its contents may change at any time.

***
## Introduction
Starting with version 1.0.0, Traffic Control supports custom Sign Packs. Making one may seem a tad complex, but we will go over every aspect of making a Sign Pack in this wiki page.

**What you'll need**
* An advanced text editor such as Notepad++ or Visual Studio Code.
   * You can also use Windows Notepad, but advanced text editors have better formatting support for JSON.
* A JSON Validator. We recommend [JSON Lint](https://jsonlint.com/)
* A UUID Generator. We recommend [UUID Generator](https://www.uuidgenerator.net/)

If you feel like this may be too much, we have an example Sign Pack available for download [here.](https://github.com/RavenholmZombie/trafficcontrol/releases/tag/ESP)

***
## Phase One - File Structure
To get started, you will need to make a .ZIP folder for your Sign Pack's files to reside inside.

Make a working folder somewhere on your computer. Inside this folder, make a folder for each shape of sign you want to add. Also make an empty `signs.json` file. It'll be necessary for Phase Two.

**Available Types:**
* `circle`
* `diamond`
* `misc`
* `rectangle`
* `square`
* `triangle`
* `custom`

An example Sign Pack would be laid out like this:

```
└── My Totally Awesome Custom Signs Pack.zip/
    ├── rectangle
    ├── square
    ├── circle
    ├── misc
    └── signs.json
```

### Making Your Sign Textures

Using any image editing software (Photoshop, GIMP, Paint.NET, or even Windows Paint), create your sign textures and save them as .PNG files to the folders inside of your working directory based on their overall shape (square signs go in the `square` folder, etc), or put them into a `custom` folder for a custom shape.

**Minecraft's symmetrical texture resolution rule applies, so ensure your textures have a symmetrical resolution (16x16, 32x32, etc) or else the game will refuse to load them!**


***

## Phase Two - Taming the JSON Beast
While it may seem complicated at first, creating your first `signs.json` file is actually pretty straightforward!

You can download an example `signs.json` file from Pastebin [here](https://pastebin.com/raw/eWpVftkt).

For the sake of ease, we'll explain how the `signs.json` file works in parts.

**Part 1 - Introduction and Definitions**
```
	"name": "My Custom Sign Pack",
	"author": "RavenholmZombie",
	"pack_id": "a7823a4d-6634-47c8-bdb5-5f39acb52a87",
	"types": 
	{
		"custom": "Custom Type"
	},
```
* `name` is what your Sign Pack will be called. This variable will be shown in-game.
* `author` is pretty self-explanatory.
* `pack_id` is a randomly generated UUID. You can use the UUID generator [we linked above](https://github.com/RavenholmZombie/trafficcontrol/wiki/Making-a-Custom-Sign-Pack#introduction) to create a UUID.
   * NOTE: It is recommended that `pack_id` be given a new UUID for each update you make to your Sign Pack.
* `types` is a list of custom sign types you want your pack to use.

**Part 2 - Defining your Signs**
```
	"signs": 
	[
		{
			"id": "0322a20d-b2df-45d3-b43a-c753273aa8ab",
			"name": "WI Sign",
			"type": "custom",
			"front": "Pixel Wisconsin Route Shield.png",
			"textlines":
			[
				{
					"label": "Route Number",
					"x": 8,
					"y": 8,
					"width": 15.5,
					"maxlength": 3,
					"xscale": 10,
					"yscale": 10,
					"halign": "center",
					"valign": "center",
					"color": 0
				}
			]
		},

```
* `id` is the UUID for this particular Sign. Again, use a randomly generated UUID for this.
* `name` is the name of your sign. This is what will be presented in-game.
* `type` refers to the shape of this sign. [See above for available shapes.](https://github.com/RavenholmZombie/trafficcontrol/wiki/Making-a-Custom-Sign-Pack#phase-one---file-structure).
* `front` refers to the texture name for this sign.
* `textlines` is a function that handles how custom text will be rendered on this sign in-game.

**Each custom sign in your pack will need to have its own dedicated block in `signs.json`**

**An example signs.json file**
```
{
	"name": "My Custom Sign Pack",
	"author": "CSX8600",
	"pack_id": "a7823a4d-6634-47c8-bdb5-5f39acb52a87",
	"types": 
	{
		"custom": "Custom Type"
	},
	"signs": 
	[
		{
			"id": "0322a20d-b2df-45d3-b43a-c753273aa8ab",
			"name": "WI Sign",
			"type": "custom",
			"front": "Pixel Wisconsin Route Shield.png",
			"textlines":
			[
				{
					"label": "Route Number",
					"x": 8,
					"y": 8,
					"width": 15.5,
					"maxlength": 3,
					"xscale": 10,
					"yscale": 10,
					"halign": "center",
					"valign": "center",
					"color": 0
				}
			]
		},
		{
			"id": "0322a20d-b2df-45d3-b43a-c753273aa8ac",
			"name": "TX Sign",
			"type": "custom",
			"front": "texas shield.png",
			"textlines":
			[
				{
					"label": "Route Number",
					"x": 8,
					"y": 6,
					"width": 12.5,
					"maxlength": 20,
					"xscale": 6,
					"yscale": 6,
					"halign": "center",
					"valign": "center",
					"color": 0
				},
				{
					"label": "Test",
					"x": 15,
					"y": 15,
					"width": 16,
					"maxlength": 20,
					"halign": "right",
					"valign": "right",
					"color": 16711680
				}
			]
		}
	]
}

```

***
## Phase 3 - Loading and Testing
Once you've gotten your .zip file created, it is now time to test it! To load your Sign Pack into Minecraft, you will need to place it in the `sign_packs` folder, which can be found in your `.minecraft` folder. If `sign_packs` is missing, create it.

Then you load up the game and, once in a world, place down a Sign block and begin looking through it for your custom signs. If they show up, then congratulations!

**TIP:** You can hot reload all Sign Packs without having to restart Minecraft by pressing `F3 + ]`