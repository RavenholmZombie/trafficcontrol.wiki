**NOTE:** This page is still under construction and its contents may change at any time.

***
## Introduction
Starting with version 1.0.0, Traffic Control supports custom Sign Packs. Making one may seem a tad complex, but we will go over every aspect of making a Sign Pack in this wiki page.

**What you'll need**
* An advanced text editor such as Notepad++ or Visual Studio Code.
   * You can also use Windows Notepad, but advanced text editors have better formatting support for JSON.
* A JSON Validator. We recommend [JSON Lint](https://jsonlint.com/)
* A UUID Generator. We recommend [UUID Generator](https://www.uuidgenerator.net/)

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