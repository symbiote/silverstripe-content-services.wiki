## Getting Started

(Assuming you're wanting to make use of the s3cdn)

1. Set up your composer.json with the following requirements

```json

    "require": {
        "php": ">=5.3.2",
        "silverstripe/cms": "3.1.2",
        "silverstripe/framework": "3.1.2",
        "silverstripe-themes/simple": "*",
        "silverstripe/sqlite3": "dev-master",
        "silverstripe/s3cdn": "dev-master",
        "silverstripe/versionedfiles": "dev-master"
    },

```

2. Apply the [patch](https://gist.github.com/nyeholt/8642905/raw/e0e26b736148b9d3460989dbec98e4d6e3bd890f/framework-p1.patch) from within the framework directory - `patch -p1 < framework-p1.patch`

3. Configure your local CDN settings

```yml
---
Name: localsettings
After: contentservices,s3services
---
Injector:
  S3Service:
    constructor:
      - YOUR_KEY
      - YOUR_SECRET
  S3ContentReader:
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: YOUR_BUCKET_NAME
# Optional: if you're using cloudfront, use that domain here. 
#      baseUrl: http://mycdn.topleveldomain.com
  S3ContentWriter:
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: YOUR_BUCKET_NAME
  ContentService:
    properties:
      stores:
        S3DevBucket:
          ContentReader: S3ContentReader
          ContentWriter: S3ContentWriter

---
Name: extensions
---

File: 
  extensions:
    - CDNFile
Folder: 
  extensions:
    - CDNFolder
Page_Controller: 
  extensions:
    - CdnControllerExtension

```


4. dev/build

5. Go into admin/themecdn, create a "Theme Cdn" object, and choose the store to put things into. Save, and trigger a sync

6. In your theme, use $requireCDN(themes/asset/path.css) instead of <% require(themes/asset/path.css) %>

7. To set all your uploads to be stored in a CDN, go to the folder in Files & Images, edit the folder, and choose which store to put content into. Subsequent file additions will be sync'd to the remote store. 

Note that when setting up the ContentService::stores property, you can assign an arbitrary name for the stores. For example, if you wanted different content stored in different buckets, you'd set up different reader/writers for the separate buckets


```yml
---
Name: localsettings
After: contentservices,s3services
---
Injector:
  S3Service:
    constructor:
      - YOUR_KEY
      - YOUR_SECRET
  S3ContentReader:
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: YOUR_BUCKET_NAME
# Optional: if you're using cloudfront, use that domain here. 
#      baseUrl: http://mycdn.topleveldomain.com
  S3ContentWriter:
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: YOUR_BUCKET_NAME
  S3OtherBucketReader:
    class: S3ContentReader
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: OTHER_BUCKET_NAME
# Optional: if you're using cloudfront, use that domain here. 
#      baseUrl: http://mycdn.topleveldomain.com
  S3OtherBucketWriter:
    class: S3ContentWriter
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: OTHER_BUCKET_NAME
  ContentService:
    properties:
      stores:
        S3DevBucket:
          ContentReader: S3ContentReader
          ContentWriter: S3ContentWriter
        S3OtherBucket:
          ContentReader: S3OtherBucketReader
          ContentWriter: S3OtherBucketWriter
```