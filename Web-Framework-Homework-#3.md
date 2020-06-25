### Spring Boot를 활용하여 Product에 대한 CRUD 메소드를 제공하는 REST API를 구현하라.

<br>

# 조건

   ### **Database 이름**

   ### ▶️ **application.properties**

   <img width="924" height="450" alt="db_name" src="https://user-images.githubusercontent.com/43202607/85670640-13e4d880-b6fc-11ea-9946-efa6ecbadda0.png">
   <img width="230" height="400" alt="db_name_workbench" src="https://user-images.githubusercontent.com/43202607/85673241-a8503a80-b6fe-11ea-9d2e-eef308272221.png">

## 

   ### **Product Table 이름**

   ### ▶️ **Product.java**

   <img width="924" height="600" alt="table_name" src="https://user-images.githubusercontent.com/43202607/85670502-ebf57500-b6fb-11ea-9772-0d786bdb2f4c.png">
   <img width="230" height="400" alt="table_name_work" src="https://user-images.githubusercontent.com/43202607/85673399-cf0e7100-b6fe-11ea-9c05-a2a9e1783ec5.png">

## 
   ### **data.sql를 이용하여 미리 10개 이상의 Product 생성**

   ### ▶️ **data.sql**

   <img width="937" height="150" alt="table_name" src="https://user-images.githubusercontent.com/43202607/85671344-c026bf00-b6fc-11ea-87d9-94db5de287cf.png">
   <img width="937" alt="insert_record_workbench" src="https://user-images.githubusercontent.com/43202607/85673580-febd7900-b6fe-11ea-9338-96da9db00a7e.png">

## 

<br><br><br>

# Rest API Method

#### Main URL: http://localhost:9090/api/v1/

| HTTP Method | URL | Operation |
|:---:|:---:|:---:|
| `POST` | http://localhost:9090/api/v1/products | Create new product |
| `GET` | http://localhost:9090/api/v1/products | Get full list of products |
| `GET` | http://localhost:9090/api/v1/products/{id} | Get details of products with id=N |
| `GET` | http://localhost:9090/api/v1/products/category/{category} | Fetch all products of a category |
| `PUT` | http://localhost:9090/api/v1/products/{id} | Modify values of product with id=N |
| `DELETE` | http://localhost:9090/api/v1/products/{id} | Delete product with id=N |

## 

<br><br><br>

# **Create/Add(POST): Create new product**

<br>

## ▶️ **Request**

<img width="1414" alt="create_request" src="https://user-images.githubusercontent.com/43202607/85695234-cd4ea880-b712-11ea-8643-516d858beef1.png">

<br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85695397-f5d6a280-b712-11ea-91c5-8d390b982957.png">

##

<br><br>

# **Retrieve/Get(GET): Get full list of products**

<br>

## ▶️ **Request**

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85695618-2c142200-b713-11ea-80ae-f090a989ac54.png">

<br><br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85695749-4c43e100-b713-11ea-84a6-6dcbedf5a7bd.png">

<img width="1414" alt="full_2" src="https://user-images.githubusercontent.com/43202607/85695807-5b2a9380-b713-11ea-954b-3a0d05807abe.png">

<img width="1414" alt="full_3" src="https://user-images.githubusercontent.com/43202607/85695833-6087de00-b713-11ea-8df1-12693e01a4ec.png">

<img width="1414" alt="full_4" src="https://user-images.githubusercontent.com/43202607/85696170-a6dd3d00-b713-11ea-88ed-ba7b66406b7c.png">

##

<br><br>

# **Retrieve/Get(GET): Get details of products with id=N**

<br>

## ▶️ **Request**

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85696521-fa4f8b00-b713-11ea-9f74-2d8a224700d8.png">

<br><br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85696535-fd4a7b80-b713-11ea-90fb-df8c30c129e2.png">

##

<br><br>

# **Retrieve/Get(GET): Fetch all products of a category**
## ▶️ **Request**

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85696827-3d116300-b714-11ea-938e-eda3b14021f1.png">

<br><br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85696852-426ead80-b714-11ea-8efb-d3e7eabd0383.png">

##

<br><br>

# **Update(PUT): Modify values of product with id=N**

<br>

## ▶️ **Request**

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85697142-7c3fb400-b714-11ea-8584-703a9bd9ba3f.png">

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85697154-7fd33b00-b714-11ea-95aa-38352c259e1a.png">

<br><br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85697247-94173800-b714-11ea-89aa-32fcd293ce2b.png">

##

<br><br>

# **Delete(DELETE): Delete product with id=N**

<br>

## ▶️ **Request**

<img width="1414" alt="full_request" src="https://user-images.githubusercontent.com/43202607/85697402-b9a44180-b714-11ea-9d1b-c7f33a5a8e55.png">

<br><br>

## ▶️ **Response**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85697415-be68f580-b714-11ea-9988-c9a18e2c16fd.png">

<br><br>

## ▶️ **Result**

<img width="1414" alt="create_response" src="https://user-images.githubusercontent.com/43202607/85697444-c3c64000-b714-11ea-8bc0-f870654cedcd.png">







