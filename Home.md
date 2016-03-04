<a name="PortalConnectors"></a>
## PortalConnectors : <code>object</code>
PortalConnectors.

**Kind**: global namespace

* [PortalConnectors](#PortalConnectors) : <code>object</code>
    * [.storageProvider](#PortalConnectors.storageProvider)
        * [new storageProvider()](#new_PortalConnectors.storageProvider_new)
        * [.getFilePath(filename, asTemporary)](#PortalConnectors.storageProvider.getFilePath) ⇒ <code>string</code>
        * [.writeFile(filename, content, asTemporary)](#PortalConnectors.storageProvider.writeFile) ⇒ <code>boolean</code>
        * [.appendFile(filename, content, asTemporary)](#PortalConnectors.storageProvider.appendFile) ⇒ <code>boolean</code>
        * [.readFile(filename, asTemporary)](#PortalConnectors.storageProvider.readFile) ⇒ <code>string</code>
        * [.readFileAt(filePath)](#PortalConnectors.storageProvider.readFileAt) ⇒ <code>string</code>
        * [.removeFile(filename, asTemporary)](#PortalConnectors.storageProvider.removeFile)
        * [.removeFileAtPath(filePath)](#PortalConnectors.storageProvider.removeFileAtPath)
        * [.getType(filename, asTemporary)](#PortalConnectors.storageProvider.getType) ⇒ <code>string</code>
        * [.getTypeAt(filePath)](#PortalConnectors.storageProvider.getTypeAt) ⇒ <code>string</code>
        * [.fileExists(filename, asTemporary)](#PortalConnectors.storageProvider.fileExists) ⇒ <code>boolean</code>
        * [.existsAtPath(filePath)](#PortalConnectors.storageProvider.existsAtPath) ⇒ <code>boolean</code>
        * [.createDir(basePath, dirName)](#PortalConnectors.storageProvider.createDir)
        * [.listAt(path)](#PortalConnectors.storageProvider.listAt) ⇒ <code>Array</code>
        * [.saveTmpOnFlash()](#PortalConnectors.storageProvider.saveTmpOnFlash)
        * [.loadFlashOnTmp()](#PortalConnectors.storageProvider.loadFlashOnTmp)
    * [.tunerConnector](#PortalConnectors.tunerConnector)
        * [new tunerConnector()](#new_PortalConnectors.tunerConnector_new)
        * [.startTuner()](#PortalConnectors.tunerConnector.startTuner)
        * [.stopTuner()](#PortalConnectors.tunerConnector.stopTuner) ⇒ <code>boolean</code>
    * [.utilsConnector](#PortalConnectors.utilsConnector)
        * [new utilsConnector()](#new_PortalConnectors.utilsConnector_new)
        * [.init()](#PortalConnectors.utilsConnector.init)
        * [.getMAC()](#PortalConnectors.utilsConnector.getMAC) ⇒ <code>string</code>
        * [.getIP()](#PortalConnectors.utilsConnector.getIP) ⇒ <code>string</code>
        * [.isPincodePurchaseEnabled()](#PortalConnectors.utilsConnector.isPincodePurchaseEnabled) ⇒ <code>boolean</code>
        * [.setParentalRating(parentalRating)](#PortalConnectors.utilsConnector.setParentalRating) ⇒ <code>boolean</code>
        * [.updateParentalRating()](#PortalConnectors.utilsConnector.updateParentalRating)
        * [.getParentalRating()](#PortalConnectors.utilsConnector.getParentalRating) ⇒ <code>string</code>
        * [.getParentalRatingValue()](#PortalConnectors.utilsConnector.getParentalRatingValue) ⇒ <code>number</code>
        * [.isParentalRatingEnabled()](#PortalConnectors.utilsConnector.isParentalRatingEnabled) ⇒ <code>boolean</code>
        * [.getBlockedChannels()](#PortalConnectors.utilsConnector.getBlockedChannels) ⇒ <code>Array</code>
        * [.enableBlockedChannels(isEnable)](#PortalConnectors.utilsConnector.enableBlockedChannels) ⇒ <code>boolean</code>
        * [.isChannelBlockEnabled()](#PortalConnectors.utilsConnector.isChannelBlockEnabled) ⇒ <code>Boolean</code>
        * [.validatePIN(password)](#PortalConnectors.utilsConnector.validatePIN) ⇒ <code>boolean</code>
        * [.getSubscriberInfo()](#PortalConnectors.utilsConnector.getSubscriberInfo) ⇒ <code>Object</code>
        * [.getSatelliteID()](#PortalConnectors.utilsConnector.getSatelliteID) ⇒ <code>string</code>
        * [.getUserID()](#PortalConnectors.utilsConnector.getUserID) ⇒ <code>number</code>
        * [.getSubscriberID()](#PortalConnectors.utilsConnector.getSubscriberID) ⇒ <code>number</code>
        * [.getServiceRegion()](#PortalConnectors.utilsConnector.getServiceRegion) ⇒ <code>string</code>
        * [.getPortalLanguage()](#PortalConnectors.utilsConnector.getPortalLanguage) ⇒ <code>string</code>
    * [.portalConnector](#PortalConnectors.portalConnector)
        * [new portalConnector()](#new_PortalConnectors.portalConnector_new)
        * [.getId()](#PortalConnectors.portalConnector.getId) ⇒ <code>number</code>
        * [.pausePortal()](#PortalConnectors.portalConnector.pausePortal)
        * [.isRunning()](#PortalConnectors.portalConnector.isRunning) ⇒ <code>boolean</code>
        * [.resumePortal(state, params, forceBack)](#PortalConnectors.portalConnector.resumePortal)
        * [.setPortalControllerState()](#PortalConnectors.portalConnector.setPortalControllerState)
        * [.getPortalControllerCurrentState()](#PortalConnectors.portalConnector.getPortalControllerCurrentState) ⇒ <code>string</code>
        * [.getPortalState()](#PortalConnectors.portalConnector.getPortalState) ⇒ <code>string</code>
        * [.deviceDiscovery(callback)](#PortalConnectors.portalConnector.deviceDiscovery)
        * [.userLogin(userId, callback)](#PortalConnectors.portalConnector.userLogin)
        * [.authConn()](#PortalConnectors.portalConnector.authConn) ⇒ <code>Promise</code>
        * [.getUserPreferences()](#PortalConnectors.portalConnector.getUserPreferences) ⇒ <code>Object</code>
    * [.STORAGE_CONSTANTS](#PortalConnectors.STORAGE_CONSTANTS) : <code>Object</code>

<a name="PortalConnectors.storageProvider"></a>
### PortalConnectors.storageProvider
**Kind**: static class of <code>[PortalConnectors](#PortalConnectors)</code>

* [.storageProvider](#PortalConnectors.storageProvider)
    * [new storageProvider()](#new_PortalConnectors.storageProvider_new)
    * [.getFilePath(filename, asTemporary)](#PortalConnectors.storageProvider.getFilePath) ⇒ <code>string</code>
    * [.writeFile(filename, content, asTemporary)](#PortalConnectors.storageProvider.writeFile) ⇒ <code>boolean</code>
    * [.appendFile(filename, content, asTemporary)](#PortalConnectors.storageProvider.appendFile) ⇒ <code>boolean</code>
    * [.readFile(filename, asTemporary)](#PortalConnectors.storageProvider.readFile) ⇒ <code>string</code>
    * [.readFileAt(filePath)](#PortalConnectors.storageProvider.readFileAt) ⇒ <code>string</code>
    * [.removeFile(filename, asTemporary)](#PortalConnectors.storageProvider.removeFile)
    * [.removeFileAtPath(filePath)](#PortalConnectors.storageProvider.removeFileAtPath)
    * [.getType(filename, asTemporary)](#PortalConnectors.storageProvider.getType) ⇒ <code>string</code>
    * [.getTypeAt(filePath)](#PortalConnectors.storageProvider.getTypeAt) ⇒ <code>string</code>
    * [.fileExists(filename, asTemporary)](#PortalConnectors.storageProvider.fileExists) ⇒ <code>boolean</code>
    * [.existsAtPath(filePath)](#PortalConnectors.storageProvider.existsAtPath) ⇒ <code>boolean</code>
    * [.createDir(basePath, dirName)](#PortalConnectors.storageProvider.createDir)
    * [.listAt(path)](#PortalConnectors.storageProvider.listAt) ⇒ <code>Array</code>
    * [.saveTmpOnFlash()](#PortalConnectors.storageProvider.saveTmpOnFlash)
    * [.loadFlashOnTmp()](#PortalConnectors.storageProvider.loadFlashOnTmp)

<a name="new_PortalConnectors.storageProvider_new"></a>
#### new storageProvider()
Storage Provider.

<a name="PortalConnectors.storageProvider.getFilePath"></a>
#### storageProvider.getFilePath(filename, asTemporary) ⇒ <code>string</code>
Gets filePath where is storaged all information in flash memory.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>string</code> - Complete path of file.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Specific filename. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.storageProvider('lastVolumeLevel', false);
```
<a name="PortalConnectors.storageProvider.writeFile"></a>
#### storageProvider.writeFile(filename, content, asTemporary) ⇒ <code>boolean</code>
Writes a new configuration file on storage.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>boolean</code> - True if file was saved.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to write. |
| content | <code>string</code> | Configuration content. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.writeFile('lastVolumeLevel', 10, true);
```
<a name="PortalConnectors.storageProvider.appendFile"></a>
#### storageProvider.appendFile(filename, content, asTemporary) ⇒ <code>boolean</code>
Appends configuration or information to an existing file.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>boolean</code> - True if file was saved.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to append. |
| content | <code>string</code> | Configuration content. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.appendFile('lastVolumeLevel', 20, false);
```
<a name="PortalConnectors.storageProvider.readFile"></a>
#### storageProvider.readFile(filename, asTemporary) ⇒ <code>string</code>
Reads a file without filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>string</code> - File content.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to read. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.readFile('lastVolumeLevel', true);
```
<a name="PortalConnectors.storageProvider.readFileAt"></a>
#### storageProvider.readFileAt(filePath) ⇒ <code>string</code>
Reads a file with filePath in flash memory.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>string</code> - File content.

| Param | Type | Description |
| --- | --- | --- |
| filePath | <code>string</code> | Filepath to read. |

**Example**
```js
storageProvider.readFileAt('/flash/prefs/wireless');
```
<a name="PortalConnectors.storageProvider.removeFile"></a>
#### storageProvider.removeFile(filename, asTemporary)
Removes a specific file without filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to remove. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.removeFile('file.json', false);
```
<a name="PortalConnectors.storageProvider.removeFileAtPath"></a>
#### storageProvider.removeFileAtPath(filePath)
Removes a specific file with filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>

| Param | Type | Description |
| --- | --- | --- |
| filePath | <code>string</code> | Filepath to remove. |

**Example**
```js
storageProvider.removeFileAtPath('/flash/var/wizard');
```
<a name="PortalConnectors.storageProvider.getType"></a>
#### storageProvider.getType(filename, asTemporary) ⇒ <code>string</code>
Gets file type without filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>string</code> - File type.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to get type. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.getFilePath('lastVolumeLevel', true);
```
<a name="PortalConnectors.storageProvider.getTypeAt"></a>
#### storageProvider.getTypeAt(filePath) ⇒ <code>string</code>
Gets file type with filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>string</code> - File type.

| Param | Type | Description |
| --- | --- | --- |
| filePath | <code>string</code> | Filepath to get type. |

**Example**
```js
storageProvider.getFilePath('/flash/var/lastVolumeLevel');
```
<a name="PortalConnectors.storageProvider.fileExists"></a>
#### storageProvider.fileExists(filename, asTemporary) ⇒ <code>boolean</code>
Checks if exists a specific file without filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>boolean</code> - True if file exists.

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Filename to check. |
| asTemporary | <code>boolean</code> | True if should get as temporary file. |

**Example**
```js
storageProvider.fileExists('someFile.txt', true);
```
<a name="PortalConnectors.storageProvider.existsAtPath"></a>
#### storageProvider.existsAtPath(filePath) ⇒ <code>boolean</code>
Checks if exists a specific file with filePath.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>boolean</code> - True if file exists.

| Param | Type | Description |
| --- | --- | --- |
| filePath | <code>string</code> | Filepath to check. |

**Example**
```js
storageProvider.existsAtPath('/flash/var/file.txt');
```
<a name="PortalConnectors.storageProvider.createDir"></a>
#### storageProvider.createDir(basePath, dirName)
Creates a directory.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>

| Param | Type | Description |
| --- | --- | --- |
| basePath | <code>string</code> | Path where will be created. |
| dirName | <code>string</code> | Directory name. |

**Example**
```js
storageProvider.createDir('/flash/var/', 'myDirectory');
```
<a name="PortalConnectors.storageProvider.listAt"></a>
#### storageProvider.listAt(path) ⇒ <code>Array</code>
Shows file list.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Returns**: <code>Array</code> - List of files.

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | Path to list. |

**Example**
```js
storageProvider.listAt('/flash/var/');
```
<a name="PortalConnectors.storageProvider.saveTmpOnFlash"></a>
#### storageProvider.saveTmpOnFlash()
Saves on temporary flash memory.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Example**
```js
storageProvider.saveTmpOnFlash();
```
<a name="PortalConnectors.storageProvider.loadFlashOnTmp"></a>
#### storageProvider.loadFlashOnTmp()
Loads temporary flash memory.

**Kind**: static method of <code>[storageProvider](#PortalConnectors.storageProvider)</code>
**Example**
```js
storageProvider.loadFlashOnTmp();
```
<a name="PortalConnectors.tunerConnector"></a>
### PortalConnectors.tunerConnector
**Kind**: static class of <code>[PortalConnectors](#PortalConnectors)</code>

* [.tunerConnector](#PortalConnectors.tunerConnector)
    * [new tunerConnector()](#new_PortalConnectors.tunerConnector_new)
    * [.startTuner()](#PortalConnectors.tunerConnector.startTuner)
    * [.stopTuner()](#PortalConnectors.tunerConnector.stopTuner) ⇒ <code>boolean</code>

<a name="new_PortalConnectors.tunerConnector_new"></a>
#### new tunerConnector()
Tuner Connector.

<a name="PortalConnectors.tunerConnector.startTuner"></a>
#### tunerConnector.startTuner()
Starts tuner.

**Kind**: static method of <code>[tunerConnector](#PortalConnectors.tunerConnector)</code>
**Example**
```js
tunerConnector.startTuner();
```
<a name="PortalConnectors.tunerConnector.stopTuner"></a>
#### tunerConnector.stopTuner() ⇒ <code>boolean</code>
Stops tuner.

**Kind**: static method of <code>[tunerConnector](#PortalConnectors.tunerConnector)</code>
**Returns**: <code>boolean</code> - True if it was stopped.
**Example**
```js
tunerConnector.stopTuner();
```
<a name="PortalConnectors.utilsConnector"></a>
### PortalConnectors.utilsConnector
**Kind**: static class of <code>[PortalConnectors](#PortalConnectors)</code>

* [.utilsConnector](#PortalConnectors.utilsConnector)
    * [new utilsConnector()](#new_PortalConnectors.utilsConnector_new)
    * [.init()](#PortalConnectors.utilsConnector.init)
    * [.getMAC()](#PortalConnectors.utilsConnector.getMAC) ⇒ <code>string</code>
    * [.getIP()](#PortalConnectors.utilsConnector.getIP) ⇒ <code>string</code>
    * [.isPincodePurchaseEnabled()](#PortalConnectors.utilsConnector.isPincodePurchaseEnabled) ⇒ <code>boolean</code>
    * [.setParentalRating(parentalRating)](#PortalConnectors.utilsConnector.setParentalRating) ⇒ <code>boolean</code>
    * [.updateParentalRating()](#PortalConnectors.utilsConnector.updateParentalRating)
    * [.getParentalRating()](#PortalConnectors.utilsConnector.getParentalRating) ⇒ <code>string</code>
    * [.getParentalRatingValue()](#PortalConnectors.utilsConnector.getParentalRatingValue) ⇒ <code>number</code>
    * [.isParentalRatingEnabled()](#PortalConnectors.utilsConnector.isParentalRatingEnabled) ⇒ <code>boolean</code>
    * [.getBlockedChannels()](#PortalConnectors.utilsConnector.getBlockedChannels) ⇒ <code>Array</code>
    * [.enableBlockedChannels(isEnable)](#PortalConnectors.utilsConnector.enableBlockedChannels) ⇒ <code>boolean</code>
    * [.isChannelBlockEnabled()](#PortalConnectors.utilsConnector.isChannelBlockEnabled) ⇒ <code>Boolean</code>
    * [.validatePIN(password)](#PortalConnectors.utilsConnector.validatePIN) ⇒ <code>boolean</code>
    * [.getSubscriberInfo()](#PortalConnectors.utilsConnector.getSubscriberInfo) ⇒ <code>Object</code>
    * [.getSatelliteID()](#PortalConnectors.utilsConnector.getSatelliteID) ⇒ <code>string</code>
    * [.getUserID()](#PortalConnectors.utilsConnector.getUserID) ⇒ <code>number</code>
    * [.getSubscriberID()](#PortalConnectors.utilsConnector.getSubscriberID) ⇒ <code>number</code>
    * [.getServiceRegion()](#PortalConnectors.utilsConnector.getServiceRegion) ⇒ <code>string</code>
    * [.getPortalLanguage()](#PortalConnectors.utilsConnector.getPortalLanguage) ⇒ <code>string</code>

<a name="new_PortalConnectors.utilsConnector_new"></a>
#### new utilsConnector()
Utils Connector.

<a name="PortalConnectors.utilsConnector.init"></a>
#### utilsConnector.init()
Initializes UtilsConnector.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
<a name="PortalConnectors.utilsConnector.getMAC"></a>
#### utilsConnector.getMAC() ⇒ <code>string</code>
Gets MAC Adress of network.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - MAC Address.
**Example**
```js
utilsConnector.getMAC();
```
<a name="PortalConnectors.utilsConnector.getIP"></a>
#### utilsConnector.getIP() ⇒ <code>string</code>
Gets IP of network.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - Network IP.
**Example**
```js
utilsConnector.getIP();
```
<a name="PortalConnectors.utilsConnector.isPincodePurchaseEnabled"></a>
#### utilsConnector.isPincodePurchaseEnabled() ⇒ <code>boolean</code>
Checks if PIN Purchase is activated.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>boolean</code> - True if PIN Purchase is activated.
**Example**
```js
utilsConnector.isPincodePurchaseEnabled();
```
<a name="PortalConnectors.utilsConnector.setParentalRating"></a>
#### utilsConnector.setParentalRating(parentalRating) ⇒ <code>boolean</code>
Sets Parental Rating.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>boolean</code> - True if Parental Rating was registered.

| Param | Type | Description |
| --- | --- | --- |
| parentalRating | <code>number</code> | Parental rating number. |

**Example**
```js
utilsConnector.setParentalRating();
```
<a name="PortalConnectors.utilsConnector.updateParentalRating"></a>
#### utilsConnector.updateParentalRating()
Updates Parental Rating.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Example**
```js
utilsConnector.updateParentalRating();
```
<a name="PortalConnectors.utilsConnector.getParentalRating"></a>
#### utilsConnector.getParentalRating() ⇒ <code>string</code>
Gets Parental Rating.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - Parental Rating.
**Example**
```js
utilsConnector.getParentalRating();
```
<a name="PortalConnectors.utilsConnector.getParentalRatingValue"></a>
#### utilsConnector.getParentalRatingValue() ⇒ <code>number</code>
Gets Parental Rating value.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>number</code> - Value of Parental Rating.
**Example**
```js
utilsConnector.getParentalRatingValue();
```
<a name="PortalConnectors.utilsConnector.isParentalRatingEnabled"></a>
#### utilsConnector.isParentalRatingEnabled() ⇒ <code>boolean</code>
Checks if Parental Rating is enabled.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>boolean</code> - True if it's enabled.
**Example**
```js
utilsConnector.isParentalRatingEnabled();
```
<a name="PortalConnectors.utilsConnector.getBlockedChannels"></a>
#### utilsConnector.getBlockedChannels() ⇒ <code>Array</code>
Gets blocked channels.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>Array</code> - Blocked channel list.
**Example**
```js
utilsConnector.getBlockedChannels();
```
<a name="PortalConnectors.utilsConnector.enableBlockedChannels"></a>
#### utilsConnector.enableBlockedChannels(isEnable) ⇒ <code>boolean</code>
Enables/Disabled blocked channels.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>boolean</code> - True if it was enabled.

| Param | Type |
| --- | --- |
| isEnable | <code>boolean</code> |

**Example**
```js
utilsConnector.enableBlockedChannels();
```
<a name="PortalConnectors.utilsConnector.isChannelBlockEnabled"></a>
#### utilsConnector.isChannelBlockEnabled() ⇒ <code>Boolean</code>
Checks if blocked channel is enabled.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>Boolean</code> - True if channel block is enabled.
**Example**
```js
utilsConnector.isChannelBlockEnabled();
```
<a name="PortalConnectors.utilsConnector.validatePIN"></a>
#### utilsConnector.validatePIN(password) ⇒ <code>boolean</code>
Validates PIN.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>boolean</code> - True if PIN was validated.

| Param | Type | Description |
| --- | --- | --- |
| password | <code>string</code> &#124; <code>number</code> | PIN number to check. |

**Example**
```js
utilsConnector.validatePIN();
```
<a name="PortalConnectors.utilsConnector.getSubscriberInfo"></a>
#### utilsConnector.getSubscriberInfo() ⇒ <code>Object</code>
Gets subscriber info.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>Object</code> - Subscriber info.
**Example**
```js
utilsConnector.getSubscriberInfo();
```
<a name="PortalConnectors.utilsConnector.getSatelliteID"></a>
#### utilsConnector.getSatelliteID() ⇒ <code>string</code>
Gets satellite ID.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - Satellite ID.
**Example**
```js
utilsConnector.getSatelliteID();
```
<a name="PortalConnectors.utilsConnector.getUserID"></a>
#### utilsConnector.getUserID() ⇒ <code>number</code>
Gets User ID.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>number</code> - User ID.
**Example**
```js
utilsConnector.getUserID();
```
<a name="PortalConnectors.utilsConnector.getSubscriberID"></a>
#### utilsConnector.getSubscriberID() ⇒ <code>number</code>
Gets subscriber ID.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>number</code> - Subscriber ID.
**Example**
```js
utilsConnector.getSubscriberID();
```
<a name="PortalConnectors.utilsConnector.getServiceRegion"></a>
#### utilsConnector.getServiceRegion() ⇒ <code>string</code>
Gets subscriber region.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - Subscriber Region.
**Todo:**: check if is subscriber or service
**Example**
```js
utilsConnector.getServiceRegion();
```
<a name="PortalConnectors.utilsConnector.getPortalLanguage"></a>
#### utilsConnector.getPortalLanguage() ⇒ <code>string</code>
Gets portal language.

**Kind**: static method of <code>[utilsConnector](#PortalConnectors.utilsConnector)</code>
**Returns**: <code>string</code> - Portal Language.
**Example**
```js
utilsConnector.getPortalLanguage();
```
<a name="PortalConnectors.portalConnector"></a>
### PortalConnectors.portalConnector
**Kind**: static class of <code>[PortalConnectors](#PortalConnectors)</code>

* [.portalConnector](#PortalConnectors.portalConnector)
    * [new portalConnector()](#new_PortalConnectors.portalConnector_new)
    * [.getId()](#PortalConnectors.portalConnector.getId) ⇒ <code>number</code>
    * [.pausePortal()](#PortalConnectors.portalConnector.pausePortal)
    * [.isRunning()](#PortalConnectors.portalConnector.isRunning) ⇒ <code>boolean</code>
    * [.resumePortal(state, params, forceBack)](#PortalConnectors.portalConnector.resumePortal)
    * [.setPortalControllerState()](#PortalConnectors.portalConnector.setPortalControllerState)
    * [.getPortalControllerCurrentState()](#PortalConnectors.portalConnector.getPortalControllerCurrentState) ⇒ <code>string</code>
    * [.getPortalState()](#PortalConnectors.portalConnector.getPortalState) ⇒ <code>string</code>
    * [.deviceDiscovery(callback)](#PortalConnectors.portalConnector.deviceDiscovery)
    * [.userLogin(userId, callback)](#PortalConnectors.portalConnector.userLogin)
    * [.authConn()](#PortalConnectors.portalConnector.authConn) ⇒ <code>Promise</code>
    * [.getUserPreferences()](#PortalConnectors.portalConnector.getUserPreferences) ⇒ <code>Object</code>

<a name="new_PortalConnectors.portalConnector_new"></a>
#### new portalConnector()
Portal Connector.

<a name="PortalConnectors.portalConnector.getId"></a>
#### portalConnector.getId() ⇒ <code>number</code>
Gets ID.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>number</code> - Portal ID.
**Example**
```js
portalConnector.getId();
```
<a name="PortalConnectors.portalConnector.pausePortal"></a>
#### portalConnector.pausePortal()
Pause Portal.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Example**
```js
portalConnector.pausePortal();
```
<a name="PortalConnectors.portalConnector.isRunning"></a>
#### portalConnector.isRunning() ⇒ <code>boolean</code>
Checks if Portal is running.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>boolean</code> - True if portal is running.
**Example**
```js
portalConnector.isRunning();
```
<a name="PortalConnectors.portalConnector.resumePortal"></a>
#### portalConnector.resumePortal(state, params, forceBack)
Resume Portal.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>

| Param | Type | Description |
| --- | --- | --- |
| state | <code>string</code> | State of Portal. |
| params | <code>Object</code> | Params to resume. |
| forceBack | <code>boolean</code> | Force to previous stage. |

**Example**
```js
portalConnector.resumePortal('RUNNING', {}, true);
```
<a name="PortalConnectors.portalConnector.setPortalControllerState"></a>
#### portalConnector.setPortalControllerState()
Sets Portal controller state.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Example**
```js
portalConnector.setPortalControllerState('PAUSED');
```
<a name="PortalConnectors.portalConnector.getPortalControllerCurrentState"></a>
#### portalConnector.getPortalControllerCurrentState() ⇒ <code>string</code>
Gets current state of controller.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>string</code> - State of Controller.
**Example**
```js
portalConnector.getPortalControllerCurrentState();
```
<a name="PortalConnectors.portalConnector.getPortalState"></a>
#### portalConnector.getPortalState() ⇒ <code>string</code>
Gets Portal state.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>string</code> - State of Portal.
**Example**
```js
portalConnector.getPortalState();
```
<a name="PortalConnectors.portalConnector.deviceDiscovery"></a>
#### portalConnector.deviceDiscovery(callback)
Discover device.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | Callback to run after successful request. |

**Example**
```js
portalConnector.getPortalState(fn);
```
<a name="PortalConnectors.portalConnector.userLogin"></a>
#### portalConnector.userLogin(userId, callback)
Logs the user.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>number</code> | User ID. |
| callback | <code>function</code> | Callback to run after successful request. |

**Example**
```js
portalConnector.getPortalState(12345, fn);
```
<a name="PortalConnectors.portalConnector.authConn"></a>
#### portalConnector.authConn() ⇒ <code>Promise</code>
Authenticates user/device.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>Promise</code> - A promise that return string if resolved or an Error if rejected.
**Example**
```js
portalConnector.authConn()
    .then(
        function(response) {
            ...
        },
        function(error) {
            ...
        }
    );
```
<a name="PortalConnectors.portalConnector.getUserPreferences"></a>
#### portalConnector.getUserPreferences() ⇒ <code>Object</code>
Gets User preferences.

**Kind**: static method of <code>[portalConnector](#PortalConnectors.portalConnector)</code>
**Returns**: <code>Object</code> - User preferences.
**Example**
```js
portalConnector.getUserPreferences();
```
<a name="PortalConnectors.STORAGE_CONSTANTS"></a>
### PortalConnectors.STORAGE_CONSTANTS : <code>Object</code>
Storage constants.

**Kind**: static constant of <code>[PortalConnectors](#PortalConnectors)</code>
