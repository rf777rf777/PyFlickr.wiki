~~To install PyFlickr, simply use pip:~~ **not available yet**
```shell
$ pip install PyFlickr
```
Then, before using, you have to download **[Chromedriver](http://chromedriver.chromium.org/downloads)** to **driver** folder and **unzip** it.

```shell
$ mkdir driver | cd driver
$ curl -O https://chromedriver.storage.googleapis.com/{VERSION}/chromedriver_{OS}.zip
$ unzip chromedriver_{OS}.zip
```

Remember to update `{VERSION}` with the latest version and `{OS}` with your computer OS.

Version **2.41** on **Mac** :
```shell
$ curl -O https://chromedriver.storage.googleapis.com/2.41/chromedriver_mac64.zip
```
Version **2.41** On **Windows** : 
```shell
$ curl -O https://chromedriver.storage.googleapis.com/2.41/chromedriver_win32.zip
```