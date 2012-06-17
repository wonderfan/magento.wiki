Upgrade the magento from 1.4 to 1.7

1.Use Magento connection to upgrade the Magento Core files;
   After upgrade, it will be 503 error on both of frontend and backend. This is because magento enter into maintenance mode.
   If it is necessary, i will compare the Magento connect mode with Mage command mode.

2.After upgrade, come across following problem:
#SQLSTATE[HY000]: General error: 1025 Error on rename#
#SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry#
============================================
-<initStatements>SET NAMES utf8 ; SET FOREIGN_KEY_CHECKS=0;SET UNIQUE_CHECKS=0;</initStatements>
-Check the duplicate  entry and remove them in the database;
============================================


3.Check any  problem when upgrading local Magento;

Mage_Core_Model_Resource_Setup  This class is used to run the sql directly or run the PHP scripts with SQL indirectly.


4.Tips;
Use mysql command source and load to load the database or use PHPMYADMIN's copy database function to copy data structure and data itself.