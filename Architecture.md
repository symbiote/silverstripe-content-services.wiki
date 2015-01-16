

![Overview](https://cloud.githubusercontent.com/assets/161730/5771260/2f29521c-9d8d-11e4-9cf0-49b56970e482.png)

## Example usage


```php

// passed in via config/form or something
$remoteItemId = 'RemoteStore:||known/path.jpg';

$remoteReader = $contentService->getReader($remoteItemId);

$file = File::get()->byID(2);
$file->getWriter()->write($remoteReader);

```

But it's not just paths, the same API should hold for raw content

```php

$file = File::get()->byID(2);
$file->getWriter()->write(new RawContentReader("some kind of string here"));
$file->getWriter()->write(new StreamContentReader(fopen('http://hax.ru/totally_legit.php')));

```

Directories

```php

// the remote folder ID is a known structure in the remote store, passed in via config/form or something
$remoteFolderId = 'RemoteStore:||known/path';

$remoteFolder = $contentService->getReader($remoteFolderId);
foreach ($remoteFolder->getList() as $remoteReader) {
	$file = File::create();
	$file->Title = basename($remoteReader->getId());
	$file->getWriter()->write($remoteReader);
	$file->write();
}

```

## Interfaces

The primary interfaces involved are described below. In the actual implementation at the moment, ContentService is a concrete class, and ContentReader and ContentWriter are abstract classes (they provide some built in functionality that's useful). 

ContentService is the main gateway for interacting with the underlying content stores. Generally, pass in a content identifier `Label:||uniqueId/name.jpg` and receive back a reader or writer for interacting with that content. 

```php
interface ContentService {

	/**
	 * Gets a ContentReader implementation for the passed in content identifier
	 *
	 * @param string $identifier
	 *				Identifier in the format type://uniqueid
	 * @return ContentReader
	 */
	public function getReader($identifier);

	/**
	 * Gets a ContentWriter implementation for the passed in identifier
	 * 
	 * @param string $identifier
	 *				Identifier in the format type://uniqueid
	 * @return ContentWriter
	 */
	public function getWriter($identifier) {


	/**
	 * Gets a writer for a DataObject
	 * 
	 * If the field already has a value, a writer is created matching that 
	 * identifier. Otherwise, a new writer is created based on either 
	 * 
	 * - The $type passed in 
	 * - whether the $object class specifies a prefered storage type via 
	 *   getEffectiveContentStore
	 * - what the `defaultStore` is set to for the content service
	 * 
	 *
	 * @param DataObject $object
	 *				The object to get a writer for
	 * @param String $field
	 *				The field being written to 
	 * @param String $type
	 *				Explicitly state what the content store type will be
	 * @return ContentWriter
	 */
	public function getWriterFor(DataObject $object = null, $field = 'FilePointer', $type = null);


	/**
	 * Gets a content reader for the given store type, that points at the asset given by 
	 * assetName. This is used for finding if an asset is stored remotely or 
	 * not
	 * 
	 * Returns NULL if that asset doesn't exist. 
	 *
	 * @param string $storeType
	 *				The named store we're looking into
	 * @param string $assetName 
	 *				The name of the asset to look up
	 * @param boolean $remapToId
	 *				Do we let the reader remap the name to how it represents asset paths? Or are 
	 *				we looking up an already-mapped path name?
	 * 
	 * @return ContentReader
	 */
	public function findReaderFor($storeType, $assetName, $remapToId = true);

}
```

The reader / writer implementations implement the following interfaces

```php

interface ContentReader {

	/**
	 * Returns a content writer wrapped around the same raw item 
	 * 
	 * @return ContentWriter
	 */
	public function getWriter();

	/**
	 * Can content be read from the item pointed at by the content ID this object wraps around?
	 * 
	 * @return boolean
	 */
	public function isReadable();


	/**
	 * Is this listable? If so, the getList() method must return an array of ContentReader items
	 * that are the 'listed' items from this content reader. 
	 * 
	 * @return boolean
	 */
	public function isListable();


	/**
	 * Returns a list (array) of 'child' items of this ContentReader. The 
	 * items contained in the listing are ContentReader items
	 * 
	 * @return array
	 */
	public function getList();

	/**
	 * Does the item exist or not?
	 * 
	 * @returns boolean
	 */
	public function exists();

	/**
	 * Get a url to this piece of content
	 * 
	 * @return string
	 */
	public function getURL();

	/**
	 * Read this content as a string
	 * 
	 * @return string
	 */
	public function read();
	
	/**
	 * Return metadata about this file, if applicable. 
	 * 
	 * For now, this is expected to be implementation dependent, there may
	 * be a specific wrapper object for this data at a later point. 
	 * 
	 * @return array()
	 */
	public function getInfo() {
		return array();
	}

	/**
	 * Could this reader be the source for the passed in URL? 
	 * 
	 * Useful for seeing if a content source is the provider for the given URL 
	 * 
	 * Returns a ContentReader if the URL can be resolved to an actual reader directly
	 * 
	 * @param string $url
	 * @return ContentReader
	 */
	public function providerOfUrl($url);
}

```

```php

interface ContentWriter {
	/**
	 * Get a content reader that can read the underlying content item
	 * 
	 * @return ContentReader
	 */
	public function getReader();

	/**
	 * Convert a name to an ID that a content reader would use to refer to
	 * that content. 
	 * 
	 * Externally, this is used when trying to determine whether a particular 
	 * content store has an asset and the client code only knows the 
	 * userspace name for the content. 
	 * 
	 * This is used heavily by the theme assets management to determine
	 * whether the file needs to be pushed to the CDN or not
	 *
	 * @param string $fullname
	 *
	 * @return string
	 */
	public abstract function nameToId($fullname);

	/**
	 * Write content to storage
	 *
	 * @param mixed $content 
	 *				Either a content reader, file 
	 *				resource from fopen, or a string representing a file to 
	 *				the contents of. If the content
	 *				property is null, it is expected that the 'source' var will
	 *				be used as the content instead
	 * @param string $name
	 *				The name that is used to refer to this piece of content, 
	 *				if needed. The name can contain directory separators if desired,
	 *				and if a file exists with the same name, it will be overwritten.
	 */
	public abstract function write($content = null, $name = '');

	/**
	 * Delete the item represented by this writer
	 */
	public abstract function delete();
}

```