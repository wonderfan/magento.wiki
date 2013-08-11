In this session, the main content of admin UI is what i plan to explore.To be specific, the form container and form are talked here.

First of all, let us look at the class relationship:

1. Your class should extend class Mage_Adminhtml_Block_Widget_Form_Container;
2. The parent class of Mage_Adminhtml_Block_Widget_Form_Container is Mage_Adminhtml_Block_Widget_Container
3. Mage_Adminhtml_Block_Widget_Container is the subclass of Mage_Adminhtml_Block_Template.

In class Mage_Adminhtml_Block_Widget_Container, it provides the template method of adding various buttons which you can use them to operate on the form. During the render process, Mage_Adminhtml_Block_Widget_Button class is responsible to output the button html with your passed attribute variables like id, class, type,onclick and etc.

class Mage_Adminhtml_Block_Widget_Form_Container overrides the _prepareLayout method and add the form block automatically.In its constructor function, it sets up the template of form container.

In the class Mage_Adminhtml_Block_Widget_Form, we can add the form elements like input, select,legend,file and etc. In the corresponding form template named form.phtml,it adds the javascript object varienForm, therefore,your methods into the prototype property of varienForm can be bound to buttons ditectly.