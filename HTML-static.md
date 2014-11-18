- [Static content delivery](#static-content-delivery)
- [MegacdnStatic API](#megacdnstatic-api)

<a name="static-content-delivery"></a>Static content delivery
-------------------------------------------------------------

Supported html-elements: `<img>`, `<link>`, `<video>`, `<audio>`.
All of the elements for which you want to enable p2p-delivery, replace the attribute `src` to `p2p-src` and `href` to `p2p-href`. 

_Example of dynamic connection to Strobe player:_

```html
<img p2p-src="img.jpg">
<link rel="stylesheet" p2p-href="style.css" media="all">

<video controls>
  <source p2p-src="/static/video.mp4" type="video/mp4">
</video>

<audio p2p-src="/static/audio.mp3" controls></audio>
```

By default, the maximum time that can be spent on downloading files is calculated as follows:

_number of unique urls to load * 300 ms + 500 ms_

If the size of the supposed content leads to the conclusion that the download will take more time, it is recommended to increase the number of milliseconds set aside for file downloads. 

To do this, add an attribute `data-timeout`, whose value will be the time (in milliseconds) required to download the file. Then connection code with this attribute could look like: 

```html
<script src="http://peer.megacdn.ru/p2p.js" type="text/javascript" data-key="demo" data-timeout="5000" defer="defer"></script>
```

<a name="megacdnstatic-api"></a>MegacdnStatic API
-------------------------------------------------

### Object initialization

```javascript
var static = new MegacdnStatic();
```

### Methods

```javascript
static.getFile(file_url, function(error, data, info));
static.getFiles(file_urls, function(error, url, data, info));
```

- `file_url` - string with address of the file you want to upload
- `file_urls` - array of urls
- `data` - base64-string with the contents of the downloaded file
- `url` - address of the downloaded file
- `info` - object with the following data:
  - `type` - way in which the file was downloaded (http/peer/cache)
  - `url` - file address
  - `start_time` - download start (unixtime-milliseconds)
  - `end_time` - download end (unixtime-milliseconds)
  - `receive_time` - time spent downloading (unixtime-milliseconds)
  - `size` - file size (bytes)
  - `speed` - download speed (KBytes/sec)