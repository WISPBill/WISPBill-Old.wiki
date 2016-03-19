### To Install WISPBill you need the following prerequisites  
*  PHP extensions mcrypt, exec and SSH2
*  A Web Server with SSL enabled  
* MYSQL Database with schema (Found on Github)  
* Ubuntu 14.04 LTS (You can try other distributions but Windows is not supported)
* [NMAP ](https://nmap.org/)

### Install Steps
1. Copy samplebillconfig.php and name it billconfig.php  

1. Adjust billconfig.php to match your needs  

1. Comment out require_once('./session.php'); in createadminuser.php and createadminuser2.php   
`// require_once('./session.php');`
1. Go to www.example.com/createadminuser.php  

1. Uncomment out require_once('./session.php'); in createadminuser.php and createadminuser2.php  
`require_once('./session.php');`

1. WISPBill is ready for use

### Special Notes
Each chron.php (Will start both Router and CPE pollers along with networkmonitor.php) will need to be set to run as a chron job (Interval is not relevant to the script I run a 5 min interval) if you want stats 