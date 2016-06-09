###  Standalone module to combine, clean and modify a set of JATS XML files
Can be used to create a monograph/edited volume from a set of  chapters or a journal  from  a  set of articles.

#### Features
* JSON based configuration
* Configurable options
 * Add Id numebering for  any tag type
 * Clean comments
 * References/Footnote on-the-fly to avoid duplicates
 * Automatic duplicate reference recognition and correction basedd on user-defined criteria 
 * Creates a zipped file of the older versions of xml

#### Source  
* [Python module](https://github.com/withanage/mpt/blob/master/static/tools/postProcess.py)
* [Configuration file](https://github.com/withanage/mpt/blob/master/static/tools/postProcessConfig.json)

#### Important functions
 * [main](https://github.com/withanage/mpt/blob/master/static/tools/postProcess.py#L382)
 * [Apply transformations](https://github.com/withanage/mpt/blob/master/static/tools/postProcess.py#L180:L195)
 * [Merge XML files](https://github.com/withanage/mpt/blob/master/static/tools/postProcess.py#L212:L240)
 * [Remove duplicate references](https://github.com/withanage/mpt/blob/master/static/tools/postProcess.py#L319#L351)
