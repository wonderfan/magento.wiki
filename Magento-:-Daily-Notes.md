All of the configuration xml files are managed by class Mage_Core_Model_Config.When the object of that class get the content of xml files, it will convert the xml file to SimpleXMLElement.What can be offered in SimpleXMLElement are API to do the hierarchy operation.

There are type options of saving the configuration information: xml file and database. First of all, it reads the setting files of modules, then read the configuration information from database.The rest key to Magento is to find the correct node and play its roles according to its types.
***