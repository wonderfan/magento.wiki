### How to handle exception and error in PHP?

***
`
try{
//your codes
}catch(Exception $e){
//handle the exception here
}
`
### How to handle exception in Magento?

***

`
require_once(self::getBaseDir() . DS . 'errors' . DS . 'report.php');
`
### Errors directory and mechanisam in Magento

***

There is one directory named errors under the root of Magento installation.This directory includes 403.php,503.php and report.php which are used to handle the 403 and 503 errors. The file report.php can handle all kinds of exceptions in Magento.When the exceptions happen during Magento runtime, report.pho would catch the detailed error messages and present them through its templates.