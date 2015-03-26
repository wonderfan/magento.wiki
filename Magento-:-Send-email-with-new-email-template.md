### The new email template:

```
Name: {{var data.name }}
Email: {{var data.email }}
Telephone: {{var data.phone }}
Booking information : {{ var  data.booking }}
```

### Send the email:

```
$emailTemplate = Mage::getModel('core/email_template')->loadByCode("booking");
$email_data = new Varien_Object();
$email_data->setData(array('name' => $name,'phone'=> $phone,'email'=>$email,'booking'=>$hotel->getName()));	
$emailTemplate->setSenderEmail(Mage::getStoreConfig('contacts/email/sender_email_identity'));
$emailTemplate->setSenderName("support");
$emailTemplate->send(Mage::getStoreConfig('contacts/email/recipient_email'),'admin', array('data'=>$email_data));
```