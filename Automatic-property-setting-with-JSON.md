Komikan lets you define properties of a manga with JSON. These properties are used when you import manga.

For any property that is a bool use ``` true ``` or ``` yes ``` for yes and ``` false ``` or ``` no ``` for no

All of these .json files go inside a folder named ``` Komikan ```(Case sensitive) in the manga's folder. You can hide it with the simple ``` chflags hidden /path/to/folder/ ``` if you want.

---

For a single manga's properties, you create a .json file that is the name of the manga's file(Including extension) with a .json on the end. An example would be if I had ``` Yuru Yuri - v010 c075.cbz ```, I would name the JSON file ``` Yuru Yuri - v010 c075.cbz.json ```. It keeps the extension in the name in case you have multiple manga under the same name with a different extension in the same folder.

For writing a single manga's JSON file, the layout goes as such

```
{
	"title":"",
	"cover-image":"",
	"series":"",
	"artist":"",
	"writer":"",
	"tags":[""],
	"group":"",
	"favourite":"",
	"lewd":""
}
```
``` title ```: This will be the title of the manga. Set it to ``` auto ``` or leave it blank and it will use the manga file's name

``` cover-image ```: The path to an image to use for the cover. The path must be absolute. If you set to to ``` auto ``` or leave it blank it will use the first page in the manga

``` series ```: The series of the manga

``` artist ```: The artist of the manga

``` writer ```: The writer of the manga

``` tags ```: The tags of the manga(Array)

``` group ```: The manga's group name

``` favourite ```: Is this manga a favourite?(Bool)

``` lewd ```: Is this manga l-lewd...?(Bool)

---

An example for ``` Yuru Yuri - v010 c075 ``` would be

```
{
	"title":"auto",
	"cover-image":"auto",
	"series":"Yuru Yuri",
	"artist":"Namori",
	"writer":"Namori",
	"tags":["Comedy", "School", "Shoujo Ai", "Slice of Life"],
	"group":"Finished",
	"favourite":"yes",
	"lewd":"no"
}
```

---

Multiple manga are slightly different. For the .json file you create a file named ``` series.json ``` in the ``` Komikan ``` folder of the manga's folder you want to use this JSON file. This file is used when you import multiple manga and will be used for all of them.

For writing a series JSON file, the layout goes as such

```
{
	"series":"",
	"artist":"",
	"writer":"",
	"tags":[""],
	"group":"",
	"favourite":"",
	"lewd":""
}
```

``` series ```: The series of the series

``` artist ```: The artist of the series

``` writer ```: The writer of the series

``` tags ```: The tags of the series(Array)

``` group ```: The group name for the series

``` favourite ```: Is this series a favourite?(Bool)

``` lewd ```: Is this series l-lewd...?(Bool)

---

An example for ``` Yuru Yuri ``` would be

```
{
	"series":"Yuru Yuri",
	"artist":"Namori",
	"writer":"Namori",
	"tags":["Comedy", "School", "Shoujo Ai", "Slice of Life"],
	"group":"Finished",
	"favourite":"false",
	"lewd":"false"
}
```