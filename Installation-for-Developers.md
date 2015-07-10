#Server Installation
BestBuy Alert relies on a Django server that provides the restful interface. This restful interface is composed of views to create watchers based on the SKU of a product. For the purposes of the class assignment, we tried to keep the current implementation simple. It should not be hard to add functionality to this infrastructure if it were needed to. 

##Requirements for installation 

`PIP`  
`Python 2.7`  

Optional: 
`virtualenv`   

Compatibility with Python 3 is not currently guaranteed. PIP is utilized to install the required Python packages. 

##Installing With PIP
It is advised to install these Python tools inside a `virtualenv` envelope. 

`pip install django`  
`pip install djangorestframework`  
`pip install requests`  
`pip install django-cors-headers`  
`pip install django-crontab`

##Running the First Time
`python manage.py makemigrations`   
`python manage.py migrate`  

##Starting the Server
`python manage.py runserver`   

##Wiping Database
`rm db.sqlite3`   
`python manage.py migrate` 

##After Altering Database Models
This is usually done after editing the models.py file  
`python manage.py makemigrations`    
`python manage.py migrate`    
  

#Client Installation 
##Requirements   
`nodejs`   
`npm`   
`bower`   
`grunt`    

In order to install the client webapp, go to the client folder and run the following:   
`npm install`    
`bower install`   

##Serving the Webapp  
`grunt serve`   


