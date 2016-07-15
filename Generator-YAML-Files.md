A Maiden Framework project can be fully generated from two very simple YAML files. One describes the  basic project and the other describes the models.

#Project YAML File

```yaml
app:
   name: service
   environment: development
   namespace: com.test
   payload_key: payload
   port: 8000
   users: True
   security:
     method: token
     header_name: X-MAIDEN-AT
     access_token: abcdefg
     endpoints:
       -create
       -edit
       -delete

 db:
   driver: postgres
   name: test
   user: test
   password: test
   host: localhost

```