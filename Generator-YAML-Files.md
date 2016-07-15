A Maiden Framework project can be fully generated from two very simple YAML files. One describes the  basic project and the other describes the models.

#Project YAML File

```yaml
app:
   name: service #the name of the app
   namespace: com.test #the app's namespace
   environment: development
   payload_key: payload #the key to use for JSON payloads
   port: 8000 #what port to run on
   users: True #whether to include a `users` table
   #security is optional. If set requests will  need 
   #to pass in either a header or a URL param  
   security: 
     method: token #currently just token
     param_name: token #the URL param for the access token
     header_name: X-MAIDEN-AT #the header for the access token
     access_token: abcdefg
 db:
   driver: postgres #or mysql (once it has been tested!)
   name: test
   user: test
   password: test
   host: localhost
```

#Model YAML File
```yaml

 - name: test 
   columns:
     - name: first_name
       type: varchar
       limit: 255
       index: True
       unique_index: True
       #you can add validations here and they will automatically be 
       #used in the generated endpoints
       validations: 
         - longer_than: 5
         - shorter_than: 10

 - name: Test2
   columns:
     - name: first_name
       type: varchar
       limit: 100
       #you can create foreign key references here
       references:
         table: test
         column: first_name
         on_delete: cascade #default is SetDefault
     - name: telephone
       type: phone #will automatically add `phone` validations and formatters
     - name: zip_code
       type: postal_code
```