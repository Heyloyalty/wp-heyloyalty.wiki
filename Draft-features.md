## Description
Wordpress plugin that integrates Woocommerce with Heyloyalty email platform for sending out emails and sms.  
It takes Wordpress memberdata and synchronize to Heyloyalty, when a buyer in Woocommerce makes a purchase it creates a wordpress user and synchronize user data to a Heyloyalty list, if the user checks "yes to newsletter" at checkout it passes also permission to send additional promotion and offers.  

## Features  

### User data
* First name
* Last name
* Adress
* City
* Postal code
* Country
* Customer no.
* E-mail
* Mobile no.
* Birthday (date field)
* Date (alternative date field)
* First order date (date field)
* Last order date (date field)
* Newsletter signup date
* Customertype
* Total orders
* Average products pr order
* Total products bourght
* Spent (average per order)
* Spent (Last order)
* Spent (Last year – calender year)
* Spent (Total)
* Discount level (procent)
* Store ordered from
* First site visit
* Last site visit
* Total site visits last 30 days
* Total site visits last year
* Discount code
* Bonus type/name/level
* Bonus point
* Bonus amount
* Bonus rate
* Bonus nextstep  

### Abandonedbasket  
If a known buyer visit your site puts products into the cart and leaves without buying, it triggers an event that sends out an email with does products in and a link to buy them. 

### Productfeeds  
Makes products available in Heyloaylty to put into emails. 

### Transactional mails  
Send invoices, notifications to buyers.

### Initial synchronization of users  
Sync all users inti Heyloyalty when you first install the plugin.  

### Autologin  
Login directly from plugin to heyloyalty

### webhooks from Heyloyalty to WooCommerce
#### Unsubscribe and Update
When setting up your Heyloyalty plugin, make sure to set up the webhook on your Heyloyalty list.
Add the following URL, with your domain in the specific place:
<br/>
<br/> <b>!!If using plain permalinks :</b>  http://YOURDOMAIN/?rest_route=/wp-heyloyalty/member
<br/>
<br/> For the rest use this : http://YOURDOMAIN/wp-json/wp-heyloyalty/member