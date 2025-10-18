Download source code
Run npm install
Setup all microservices
Test all business logic with POSTMAN

Docker compose up --bulid
![alt](./public/img/image.png)
Chạy lại docker:
docker-compose up -d
![alt](./public/img/image%20copy%2010.png)
Dừng và xóa docker:
docker-compose down
Kiểm tra container:
Docker ps
![alt](./public/img/image%20copy%2011.png)
-------------------------------------------------------
**Postman
REGISTER THEM TAI KHOAN
![alt](./public/img/image%20copy.png)
LOGIN 
![alt](./public/img/image%20copy%202.png)
CREATE PRODUCT
![alt](./public/img/image%20copy%203.png)
![alt](./public/img/image%20copy%204.png)
![alt](./public/img/image%20copy%205.png)
GET PRODUCT LAY RA DANH SACH
![alt](./public/img/image%20copy%206.png)
![alt](./public/img/image%20copy%207.png)
ORDER PRODUCT
![alt](./public/img/image%20copy%208.png)
![alt](./public/img/image%20copy%209.png)
----------------------------------------------------------------
**MONGODB:
docker exec -it mongodb mongosh
![alt](./public/img/image%20copy%2012.png)
show dbs
![alt](./public/img/image%20copy%2013.png)
use authdb
show collections
db.userdb.find().pretty()
![alt text](./public/img/image%20copy%2014.png)
use productdb
show collections
db.products.find().pretty()
![alt](./public/img/image%20copy%2015.png)
use orderdb
show collections
db.orders.find().pretty()
![alt](./public/img/image%20copy%2016.png)