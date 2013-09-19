All of the configuration xml files are managed by class Mage_Core_Model_Config.When the object of that class get the content of xml files, it will convert the xml file to SimpleXMLElement.What can be offered in SimpleXMLElement are API to do the hierarchy operation.

There are type options of saving the configuration information: xml file and database. First of all, it reads the setting files of modules, then read the configuration information from database.The rest key to Magento is to find the correct node and play its roles according to its types.
***
The config.xml of catalog rule and sale rule:

1. The parent tag is config;

2. There are children like modules,global,adminhtml,frontend,crontab,default;

3. Get the product from the observer object;

4. get the web site id;

5. get the catalog rules;

6. apply the rule to product;

***
