Albums and Folders
==================

Generally, a fotoDen website can look like this:

    root
    \ Folder
    | \ Album
    | \ Album
    | | \ Folder
    | \ Album
    \ Folder
    | \ Folder
    | | \ Album
    | \ Folder
    | | \ Album

In essence, folders and albums can be nested into
each other.

Folders
-------

Folders can contain only two things: albums and folders.
These are recommended to be used to organize your
gallery into subsections - rather than have a flat
structure, you can have a nested structure of
albums and folders to organize your gallery into
isolated sections.

Folders can have a **thumbnail**, as well as
a **description**. It's recommended to keep your
thumbnails small, and descriptions short. This helps
preserve bandwidth (in terms of thumbnails), as well
as summarize what the folder/album contains.

Folder metadata is stored in JSON format as a file,
and looks like this generally (as of v0.2.0):

```````````````````````````````` json
{
	"name": "A Gallery",
	"desc": "This is a gallery.",
	"shortName": "a_gallery",
	"type": "folder",
	"thumbnail": true,
	"itemAmount": 0,
	"subfolders": [
		"an_album",
		"another_album"
	],
	"static": false
}
`````````````````````````````````````
As of v0.2.0:
- `name` : (string) the name of the folder
- `desc` : (string) the description of the folder
- `shortName` : (string) the canonical name of the folder as a directory
- `type` : (string) the type of folder
- `thumbnail` : (bool) indicates whether or not the folder has a thumbnail
- `itemAmount` : (int) (ALBUM USE ONLY) indicates the amount of items in a folder
- `subfolders` : (string array) an array of canonical folder names
- `static` : (bool) indicates if a page already has the folder information baked in

Albums
------

Essentially, an album is a special type of folder.
Albums contain photos, which all link to a special
viewer within the album's directory. Albums
can contain what a folder can as well, so
albums can have nested folders or albums.

Albums will display all the photos in an album
at a set size - it's recommended that this size
be small as well, in order to avoid excessive
loading times, as well as overloading the
viewer's bandwidth.

Equally, a host can set individual descriptions
for photos by allowing extra metadata - these are
all saved as JSON in a separate folder.

Albums use the same JSON format as a folder,
but add another special file that acts as
a list of images in the folder.

``````````````````````````````````````````````` json
{
	"metadata": true,
	"items": [ "image0.jpg", "image1.jpg", ... ]
}
````````````````````````````````````````````````````

As of v0.2.0:
- `metadata` : (bool) indicates if the album's photos have any extra user metadata or not
- `items` : (string array) an array of all the photos in the album - this may or may not be sorted

Album structure:

    album
    | \ img
    | | \ [sizes]
    | | | \ [images]
    | | \ meta
    | \ [subdirectories]


