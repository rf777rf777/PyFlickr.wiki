<a id="photo_direct" />

You can get photo's direct url, just input size page url to [PyFlickr.getPhotoDirectUrl](#get_photo_direct_url) . 

<a id="get_photo_direct_url" />

### ✏️ PyFlickr.getPhotoDirectUrl

#### 🔸  **` PyFlickr.getPhotoDirectUrl([size_page_url])`**

#### Parameters :

|    Name     | Type |    Description    | 
| ----------- | ---- | ----------------- |
| size_page_url   | str  | Size page url is like: https://www.flickr.com/photos/139958401@N06/44277691471/sizes/c |

#### Example :

```python=3.6
small_240_page = "https://www.flickr.com/photos/139958401@N06/44277691471/sizes/c/"

# Return https://c2.staticflickr.com/2/1896/43371871895_d1ab713987_m.jpg
target_photo_direct = PyFlickr.getPhotoDirectUrl(size_page_url = small_240_page)
```