### To Install WISPBill you need the following prerequisites  
*  PHP extensions mcrypt and SSH2  
*  A Web Server with SSL enabled  
* MYSQL Database with schema (Found on Github)  

### Install Steps
1. Copy samplebillconfig.php and name it billconfig.php  
1. Adjust billconfig.php to match your needs  
1. Comment out require_once('./session.php'); in createadminuser.php and createadminuser2.php  
1. Go to www.example.com/createadminuser.php  
1. Uncomment out require_once('./session.php'); in createadminuser.php and createadminuser2.php  
1. WISPBill is ready for use