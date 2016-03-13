Komikan lets you define properties of a manga with JSON. These properties are used when you import manga.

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
	"favourite":bool,
	"lewd":bool
}
```
``` title ```: This will be the title of the manga. Set it to ``` auto ``` or leave it blank and it will use the manga file's name

``` cover-image ```: The path to an image to use for the cover. The path must be absolute. If you set to to ``` auto ``` or leave it blank it will use the first page in the manga

``` series ```: The series of the manga

``` artist ```: The artist of the manga

``` writer ```: The writer of the manga

``` tags ```: The tags of the manga(Array)

``` group ```: The manga's group name

``` favourite ```: Is this manga a favourite?

``` lewd ```: Is this manga l-lewd...?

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
	"favourite":true,
	"lewd":false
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
	"favourite":bool,
	"lewd":bool
}
```

``` series ```: The series of the series

``` artist ```: The artist of the series

``` writer ```: The writer of the series

``` tags ```: The tags of the series(Array)

``` group ```: The group name for the series

``` favourite ```: Is this series a favourite?

``` lewd ```: Is this series l-lewd...?

---

An example for ``` Yuru Yuri ``` would be

```
{
	"series":"Yuru Yuri",
	"artist":"Namori",
	"writer":"Namori",
	"tags":["Comedy", "School", "Shoujo Ai", "Slice of Life"],
	"group":"Finished",
	"favourite":false,
	"lewd":false
}
```


---

In addition to the previous 2, theres is one more type of metadata JSON, Migration JSON. Internally this is usually called ``` internal JSON ```, but externally its called migration. This JSON keeps extra values for internal things like Sharpness/Color adjustments, current page, ETC.

For writing a migration JSON file(You can select manga and do Komikan/Export Metadata for Selected for Migration and it will output the migration JSON), the layout goes as such

```
{
    "title":"",
    "cover-image":"", 
    "series":"",
    "artist":"",
    "writer":"",
    "tags":[""], 
    "group":"",
    "favourite":bool,
    "lewd":bool,
    "current-page":int,
    "page-count":int,
    "filename":"",
    "saturation":float,
    "brightness":float,
    "contrast":float,
    "sharpness":float
}
```
``` title ```: This will be the title of the manga. Set it to ``` auto ``` or leave it blank and it will use the manga file's name

``` cover-image ```: The path to an image to use for the cover. The path must be absolute. If you set to to ``` auto ``` or leave it blank it will use the first page in the manga

``` series ```: The series of the manga

``` artist ```: The artist of the manga

``` writer ```: The writer of the manga

``` tags ```: The tags of the manga(Array)

``` group ```: The manga's group name

``` favourite ```: Is this manga a favourite?

``` lewd ```: Is this manga l-lewd...?

``` current-page ```: The current page you are at in the manga

``` page-count ```: The amount of pages in the manga

``` filename ```: The name of the manga file(Unused)

``` saturation ```: The saturation amount for the reader(Default 1.0)

``` brightness ```: The brightness amount for the reader(Default 0.0)

``` contrast ```: The contrast amount for the reader(Default 1.0)

``` sharpness ```: The sharpness amount for the reader(Default 1.0)

An example for ``` Yuru Yuri ``` would be

```
{
    "title":"Yuru Yuri - v009 c068e",
    "cover-image":"Yuru Yuri - v009 c068e.cbz.png", 
    "series":"Yuru Yuri",
    "artist":"Namori",
    "writer":"Namori",
    "tags":["Comedy", "School", "Shoujo Ai", "Slice of Life"], 
    "group":"Finished",
    "favourite":false,
    "lewd":false,
    "current-page":3,
    "page-count":13,
    "filename":"Yuru Yuri - v009 c068e.cbz",
    "saturation":1.0,
    "brightness":0.0,
    "contrast":1.0,
    "sharpness":0.0
}
```