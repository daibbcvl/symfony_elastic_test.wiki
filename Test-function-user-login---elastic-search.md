# User
##Create database

Go to the root of source and run the following command to creat m_users table
> php app/console doctrine:schema:update --force

## Create user

site_url/app_dev.php/generateuser

## Login page:

array('user1'=>'ROLE_USER','user2'=>'ROLE_USER','admin1'=>'ROLE_ADMIN','admin2'=>'ROLE_ADMIN','supper_admin'=>'ROLE_SUPER_ADMIN');
        
**Login to url:**
site_url/app_dev.php/login

**The following url depends on ROLE:**

* site_url/app_dev.php/book: ROLE_USER (user1)
* site_url/app_dev.php/book1: ROLE_ADMIN (admin1)
* site_url/app_dev.php/book2: ROLE_SUPER_ADMIN (supper)

# Document
## Add new document

URL: site_url/app_dev.php/create_doc

##Search document by word or a part of word:



* URL: 
site_url/app_dev.php/find_doc/{word}

* VD:
 * site_url/app_dev.php/find_doc/acme
 * site_url/app_dev.php/find_doc/Acme
 * site_url/app_dev.php/find_doc/EST5













