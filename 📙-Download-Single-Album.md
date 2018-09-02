**PyFlick** provide a class function to download whole single Album : [PyFlickr.singleAlbum_DL](#singleAlbum_DL)

<a id="singleAlbum_DL" />

## ✏️ PyFlickr.singleAlbum_DL

#### 🔸 **`PyFlickr.singleAlbum_DL([album_url], [album_name_to_save], [album_photo_size], [folder_path], [limit_trigger], [limit_page], [chunk_size])`**

#### Parameters :

|    Name     | Type |    Description    | 
| ----------- | ---- | ----------------- |
| album_url   | str  | This album_url is like: https://www.flickr.com/photos/139958401@N06/albums/72157670574464187 |
| album_name_to_save   | str  | Name your album to be downloaded. Default **album_name_to_save is an empty string**, and it will save with original album name.  |
| album_photo_size   | str  | Give a photo_size string from Photo Instance Properties (see [Photo Size Information](#https://github.com/rf777rf777/PyFlickr/wiki/%F0%9F%93%95-Photo-Size-Information)). Default **album_photo_size = "medium_800"**, and it will apply to all photos in that album. |
| folder_path   | str  | Give a folder_path string to set where to save your album. Default **folder_path is an empty string**, and your album will be save locally. |
| limit_trigger   | bool  | It is uesd to set a limit to the returning pages through there are perhaps too many photos in that album. Default **limit_trigger = True** .  |
| limit_page   | int  | The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** . |
| chunk_size   | int  | Set chunk_size of your download. Default **chunk_size = 512** |

#### Example :

```python
target_album = "https://www.flickr.com/photos/139958401@N06/albums/72157670574464187"

# Download whole album photos in a folder named "Tainan_Taiwan"(album's original name)
PyFlickr.singleAlbum_DL(album_url = target_album)

# Download whole album photos with album_photo_size = "large_2048"
PyFlickr.singleAlbum_DL(album_url = target_album, album_photo_size = "large_2048")

# Download whole album photos in a folder named "New_Album" which in another folder named "ALBUM_FILE"
PyFlickr.singleAlbum_DL(album_url = target_album, album_name_to_save = "New_Album", folder_path = "ALBUM_FILE")
```