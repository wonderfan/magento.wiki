**Add the menu**

In the adminhtml.xml file, we can define the menu to render the import functionality.

`<action>adminhtml/import</action>`

**Import settings**

1. The supported file format : csv and xml;
2. The entitites can be imported : customer and product
3. The product types can be imported : simple, configurable and groupded

**The controller**

`class Mage_ImportExport_Adminhtml_ImportController extends Mage_Adminhtml_Controller_Action`

The methods in the ImportController:

1. constructor method : __construct and _construct;
2. hasAction method : use is_callable to check whether the action method exists or not;
3. _initAction method : use this method to initialize layout;
4. indexAction method : render the layout;
5. validateAction method : check data whether they are valid;
6. startAction method : process the uploaded files and import data.
