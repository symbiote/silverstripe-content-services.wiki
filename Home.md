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
      bucket: ssdevbucket
# Optional: if you're using cloudfront, use that domain here. 
#      baseUrl: http://mycdn.topleveldomain.com
  S3ContentWriter:
    type: prototype
    properties:
      s3Service: %$S3Service
      bucket: ssdevbucket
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