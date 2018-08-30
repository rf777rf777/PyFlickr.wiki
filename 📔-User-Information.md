If you want to get someone's user information, you should create a [User Instance](#user_instance), and use [Instance methods](#instance_method).

<a id="user_instance" />

## ✏️ User Instance

#### 🔸 **`PyFlickr.getUser([user_id])`** - Get User instance

#### Parameters :

|    Name     | Type |    Description    | 
| ----------- | ---- | ----------------- |
| user_id     | str  | Find this parameter at someone's flickr url, like this :![user_id](https://upload.cc/i1/2018/08/28/sYzCIg.png)|

#### Example :

```python=3.6
user = PyFlickr.getUser(user_id="139958401@N06")
```


***


<a id="instance_method" />

## ✏️ Instance methods

Now, you get a **User instance** named **user**, and it has **6** methods : [getAbout](#get_about), [getPhotoStream](#get_photo_stream), [getAlbums](#get_albums), [getFaves](#get_faves), [getGalleries](#get_galleries), [getGroups](#get_groups).

<a id="get_about" />

#### 🔸 **`user.getAbout()`** - Get User About

#### Parameters : 
This method has no parameters.

#### Example : 
```python=3.6
user_about = user.getAbout()
```

#### Return Data : 
```json
{
  "title": "Syashin Chen",
  "subtitle": "PythonTest",
  "avatar": "https://s.yimg.com/pw/images/buddyicon01_r.png#139958401@N06",
  "followers": "3",
  "following": "3",
  "description": "For PyFlickr Test",
  "infos": {
    "Joined": "March 2016",
    "Hometown": "Tainan",
    "Current city": "Hsinchu",
    "Country": "Taiwan",
    "Website": "https://medium.com/@Syashin"
  },
  "general_stats": {
    "views": "518",
    "tags": "0",
    "map": "0",
    "favorites": "2",
    "groups": "2"
  },
  "showcase_photos": [
    "https://www.flickr.com/photos/139958401@N06/43371867585/",
    "https://www.flickr.com/photos/139958401@N06/43371866885/"
  ],
  "popular_photos": [
    "https://www.flickr.com/photos/139958401@N06/44277693001/",
    "https://www.flickr.com/photos/139958401@N06/44277691471/"
  ]
}
```

***

<a id="get_photo_stream" />

#### 🔸 **`user.getPhotoStream([limit_trigger],[limit_page])`** - Get User Photostream

#### Parameters : 

|      Name     |   Type   |   Description   | 
| ------------- | -------- |  -------------  |
| limit_trigger |   bool   |   It is uesd to set a limit to the returning pages through there are perhaps too many photos on **Photostream Page**. Default **limit_trigger = True** .   |
| limit_page    |   int    |   The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** .  |

#### Example : 

```python=3.6
# Return 1 page of PhotoStream Page.
user_photo_stream = user.getPhotoStream()

# Return 3 pages of PhotoStream Page.
user_photo_stream = user.getPhotoStream(limit_page = 3)

# Return all pages of PhotoStream Page.
user_photo_stream = user.getPhotoStream(limit_trigger = False)
```
#### Return Data : 
```json
{
  "Limit_Trigger": "False",
  "Limit_Page": "None",
  "Time_Spend": 19,
  "PhotoStream_Count": 26,
  "PhotoStream_Result": {
    "44277693001": "https://www.flickr.com/photos/139958401@N06/44277693001/",
    "43371871895": "https://www.flickr.com/photos/139958401@N06/43371871895/",
    "43371871115": "https://www.flickr.com/photos/139958401@N06/43371871115/",
    "44277691911": "https://www.flickr.com/photos/139958401@N06/44277691911/",
    "44277691471": "https://www.flickr.com/photos/139958401@N06/44277691471/",
    ...more
  }
}
```

***

<a id="get_albums" />

#### 🔸 **`user.getAlbums([limit_trigger],[limit_page])`** - Get User Albums

#### Parameters : 

|      Name     |   Type   |   Description   | 
| ------------- | -------- |  -------------  |
| limit_trigger |   bool   |   It is uesd to set a limit to the returning pages through there are perhaps too many albums on **Album Page**. Default **limit_trigger = True** .   |
| limit_page    |   int    |   The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** . |

#### Example : 

```python=3.6
# Return 1 page of Albums Page.
user_albums = user.getAlbums()

# Return 3 pages of Albums Page.
user_albums = user.getAlbums(limit_page = 3)

# Return all pages of Albums Page.
user_albums = user.getAlbums(limit_trigger = False)
```
#### Return Data : 
```json
{
  "Albums_Count": 2,
  "Albums_Result": {
    "72157670574464187": {
      "title": "Tainan_Taiwan",
      "url": "https://www.flickr.com/photos/139958401@N06/albums/72157670574464187"
    },
    "72157700310278564": {
      "title": "Travel_to_Japan",
      "url": "https://www.flickr.com/photos/139958401@N06/albums/72157700310278564"
    }
  },
  "Limit_Page": 1,
  "Limit_Trigger": "True",
  "Time_Spend": 21
}
```

***

<a id="get_faves" />

#### 🔸 **`user.getFaves([limit_trigger],[limit_page])`** - Get User Favorite Photos

#### Parameters : 

|      Name     |   Type   |   Description   | 
| ------------- | -------- |  -------------  |
| limit_trigger |   bool   |   It is uesd to set a limit to the returning pages through there are perhaps too many favorites photo on **Faves Page**. Default **limit_trigger = True** .   |
| limit_page    |   int    |   The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** . |

#### Example : 

```python=3.6
# Return 1 page of Faves Page.
user_favorites = user.getFaves()

# Return 3 pages of Faves Page.
user_favorites = user.getFaves(limit_page = 3)

# Return all pages of Faves Page.
user_favorites = user.getFaves(limit_trigger = False)
```
#### Return Data : 
```json
{
  "Faves_Count": 2,
  "Faves_Result": {
    "42447232940": "https://www.flickr.com/photos/bahnlandschaften/42447232940",
    "9480817678": "https://www.flickr.com/photos/othree/9480817678"
  },
  "Limit_Page": 1,
  "Limit_Trigger": "True",
  "Time_Spend": 19
}
```

***

<a id="get_galleries" />

#### 🔸 **`user.getGalleries([limit_trigger],[limit_page])`** - Get User Galleries

#### Parameters : 

|      Name     |   Type   |   Description   | 
| ------------- | -------- |  -------------  |
| limit_trigger |   bool   |   It is uesd to set a limit to the returning pages through there are perhaps too many Galleries on **Galleries Page**. Default **limit_trigger = True** .   |
| limit_page    |   int    |   The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** . |

#### Example : 

```python=3.6
# Return 1 page of Galleries Page.
user_galleries = user.getGalleries()

# Return 3 pages of Galleries Page.
user_galleries = user.getGalleries(limit_page = 3)

# Return all pages of Galleries Page.
user_galleries = user.getGalleries(limit_trigger = False)
```
#### Return Data : 
```json
{
  "Galleries_Count": 0,
  "Galleries_Result": {},
  "Limit_Page": "None",
  "Limit_Trigger": "False",
  "Time_Spend": 15
}
```

***

<a id="get_groups" />

#### 🔸 **`user.getGroups([limit_trigger],[limit_page])`** - Get User Groups

#### Parameters : 

|      Name     |   Type   |   Description   | 
| ------------- | -------- |  -------------  |
| limit_trigger |   bool   |   It is uesd to set a limit to the returning pages through there are perhaps too many Galleries on **Galleries Page**. Default **limit_trigger = True** .   |
| limit_page    |   int    |   The limit number of returning pages. Default **limit_page = 1**, and will be **invalid** when **limit_trigger = False** .  |

#### Example : 

```python=3.6
# Return 1 page of Groups Page.
user_groups = user.getGroups()

# Return 3 pages of Groups Page.
user_groups = user.getGroups(limit_page = 3)

# Return all pages of Groups Page.
user_groups = user.getGroups(limit_trigger = False)
```
#### Return Data : 
```json
{
  "Limit_Trigger": "True",
  "Limit_Page": 1,
  "Time_Spend": 16,
  "Groups_Count": 2,
  "Groups_Result": {
    "challengefactory": {
      "url": "https://www.flickr.com/groups/challengefactory/",
      "title": "工厂的挑战",
      "members": {
        "numbers": "5,596",
        "url": "https://www.flickr.com/groups/challengefactory/members"
      },
      "photos": {
        "numbers": "105,913",
        "url": "https://www.flickr.com/groups/challengefactory/pool"
      },
      "discuss": {
        "numbers": "145,829",
        "url": "https://www.flickr.com/groups/challengefactory/discuss"
      }
    },
    "35mmphotography": {
      "url": "https://www.flickr.com/groups/35mmphotography/",
      "title": "35mm - Photography",
      "members": {
        "numbers": "6,565",
        "url": "https://www.flickr.com/groups/35mmphotography/members"
      },
      "photos": {
        "numbers": "150,793",
        "url": "https://www.flickr.com/groups/35mmphotography/pool"
      },
      "discuss": {
        "numbers": "19",
        "url": "https://www.flickr.com/groups/35mmphotography/discuss"
      }
    }
  }
}
```