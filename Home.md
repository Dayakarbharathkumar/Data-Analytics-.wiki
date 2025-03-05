# **Beginner: Google Cloud Data Analytics Certificate**
## 5 activities (Managed by Google Cloud) QWIKLABS
-----------------------------------------------------------------------------------------------------
TO GET FREE CREDITS FOR LABS:

STEP-1 : SEARCH FOR GOOGLE CLOUD SKILL BOOST\
STEP-2 : SIGN IN AS STUDENT\
STEP-3 : FOLLOW THE SIGN IN PROCESS YOU WILL BE CREDITED WITH 35 CREDITS IN YOUR GOOGLE ACCOUNT\
STEP-4 : FOR EACH LAB THERE NEED 2 CREDITS SO FOLLOW THE QWIKLABS STEPS BELOW AND USE THEM WISELY

------------------------------------------------------------------------------------------------------
# **01  Introduction to Data Analytics in Google Cloud**
## The role of a cloud data analyst
### Navigate Big Query
**1. start the lab with 2 credits**\
**2. now on the left side you will get the login details like: E-mail ID, Password login using them**\
![image](https://github.com/user-attachments/assets/6e4c1488-3594-49a6-b592-7b9f88aba614)\
**3. after sign in you will see the google cloud shell on the desktop**\
![image](https://github.com/user-attachments/assets/3459601e-2851-43b9-9c1e-14190073b7c8)\
**4. on the top right corner you will find the "Activate cloud shell" click on it**\
![image](https://github.com/user-attachments/assets/9f2f61ea-41a8-4d7f-9128-928dfb8a441a)\
**5. expand the cloud shell and it will be like this**\
![image](https://github.com/user-attachments/assets/91f0b062-39d8-4879-80cb-004c30eb69c5)\
**6. now copy and paste the following code given below and click enter**
```
curl -LO raw.githubusercontent.com/quiccklabs/Labs_solutions/master/Navigate%20BigQuery/quicklab.sh
sudo chmod +x quicklab.sh
./quicklab.sh
```
**7. after that check the progress**\
![image](https://github.com/user-attachments/assets/7392d026-7d94-4609-abf5-eb3ade5b9ccd)\
![image](https://github.com/user-attachments/assets/933e70bf-2c19-4391-ae09-0f1a4d3deb6a)\
**8. check the progress given below and answer the questions if given**\
![image](https://github.com/user-attachments/assets/e728cba6-3521-4757-b21d-5499846f48a7)\
**9. End the lab**

***


# **02 Data Management and Storage in the Cloud**
## Introduction to data management and storage in the cloud
### Explore flat and nested data types in Big Query
**1. start the lab with 2 credits**\
**2. now on the left side you will get the login details like: E-mail ID, Password login using them**\
![image](https://github.com/user-attachments/assets/6e4c1488-3594-49a6-b592-7b9f88aba614)\
**3. after sign in you will see the google cloud shell on the desktop**\
![image](https://github.com/user-attachments/assets/3459601e-2851-43b9-9c1e-14190073b7c8)\
**4. on the top right corner you will find the "Activate cloud shell" click on it**\
![image](https://github.com/user-attachments/assets/9f2f61ea-41a8-4d7f-9128-928dfb8a441a)\
**5. expand the cloud shell and it will be like this**\
![image](https://github.com/user-attachments/assets/91f0b062-39d8-4879-80cb-004c30eb69c5)\
**6. now copy and paste the following code given below and click enter**
```
curl -LO raw.githubusercontent.com/Techcps/GSP/master/Explore%20flat%20and%20nested%20data%20types%20in%20BigQuery/techcps.sh
sudo chmod +x techcps.sh
./techcps.sh
```
**7. after that check the progress**\
![image](https://github.com/user-attachments/assets/80063e69-6001-4ae5-87d9-d96883518435)\
![image](https://github.com/user-attachments/assets/933e70bf-2c19-4391-ae09-0f1a4d3deb6a)\
**8. check the progress given below and answer the questions if given**\
![image](https://github.com/user-attachments/assets/e728cba6-3521-4757-b21d-5499846f48a7)\
**9. End the lab**
------------------------------------------------------------------------------------------------------------------------------------
========================================================================
------------------------------------------------------------------------------------------------------------------------------------
### Identify different batch and streaming data sources
**1. start the lab with 2 credits**\
**2. now on the left side you will get the login details like: E-mail ID, Password login using them**\
![image](https://github.com/user-attachments/assets/6e4c1488-3594-49a6-b592-7b9f88aba614)\
**3. after sign in you will see the google cloud shell on the desktop**\
![image](https://github.com/user-attachments/assets/3459601e-2851-43b9-9c1e-14190073b7c8)\
**4. click on the "Navigation menu" on the top left corner**\
![image](https://github.com/user-attachments/assets/afcd7330-0587-47a1-ac62-938cc2fa2d21)\
**5. click on BigQuery and expand the page**\
![image](https://github.com/user-attachments/assets/bc7074d8-951a-4f88-b2ca-139237eef8e0)\
**6. click on the arrow**\
![image](https://github.com/user-attachments/assets/e3a01397-6416-4554-8bfe-a3af1ab2a407)\
![image](https://github.com/user-attachments/assets/b20b39a0-ace5-41c0-8987-ef2c22c9b9ae)\
**7. click on 'thelook_gcda' from the data set**\
![image](https://github.com/user-attachments/assets/805c51a2-3465-41b3-a267-e992f96e88a2)\
**8. Select the table named 'shopping_cart'**\
![image](https://github.com/user-attachments/assets/1c5f18a3-f2d5-449a-9702-50b8ab128e4c)\
**9. click on pre untitled query**\
![image](https://github.com/user-attachments/assets/65fa3677-f10a-4c0d-b374-33c5080dedfb)\
**10. copy the below code and paste it in untitled query**
```
SELECT *
FROM `thelook_gcda.shopping_cart`
ORDER BY created_at DESC
LIMIT 10;
```
**11. click on run**\
**12. run again after 10 sec**\
**13. click on orders on the left side table**\
![image](https://github.com/user-attachments/assets/cc2d8629-febd-4fb2-9e3d-356ec21a284a)\
**14. copy the code below and paste it in a new untitled query**
````
SELECT *
FROM `thelook_gcda.orders`
ORDER BY created_at DESC
LIMIT 10;
````
**15. run the program**\
**16. run again after 10 sec**\
**17. add new untitled query and paste the code given below**
````
SELECT
 p.category,
 FORMAT_TIMESTAMP("%H:%M", sc.created_at) as added_at_minute,
 sum(sc.quantity) as sum_quantity
FROM
 `thelook_gcda.shopping_cart` sc
INNER JOIN
 `thelook_gcda.products` p
ON
 p.id = sc.product_id
WHERE
 p.category = 'Jeans'
 AND sc.created_at > timestamp_sub(current_timestamp(), INTERVAL 1 HOUR)

GROUP BY p.category, added_at_minute
ORDER BY added_at_minute DESC;
````
**18. run atleast 3 times in a gap of 10sec and see the results**\
**19. after that check the progress**\
**20. check the progress given below and answer the questions if given**\
**21. End the lab**
------------------------------------------------------------------------------------------------------------------------------------
========================================================================
------------------------------------------------------------------------------------------------------------------------------------
### Explore a lakehouse
**1. start the lab with 2 credits**\
**2. now on the left side you will get the login details like: E-mail ID, Password login using them**\
![image](https://github.com/user-attachments/assets/6e4c1488-3594-49a6-b592-7b9f88aba614)\
**3. after sign in you will see the google cloud shell on the desktop**\
![image](https://github.com/user-attachments/assets/3459601e-2851-43b9-9c1e-14190073b7c8)\
**4. on the top right corner you will find the "Activate cloud shell" click on it**\
![image](https://github.com/user-attachments/assets/9f2f61ea-41a8-4d7f-9128-928dfb8a441a)\
**5. expand the cloud shell and it will be like this**\
![image](https://github.com/user-attachments/assets/91f0b062-39d8-4879-80cb-004c30eb69c5)\
**6. now copy and paste the following code given below and click enter**
```
curl -LO raw.githubusercontent.com/Techcps/Google-Cloud-Skills-Boost/master/Explore%20a%20lakehouse/techcps.sh
sudo chmod +x techcps.sh
./techcps.sh
```
**7. after that check the progress**\
![image](https://github.com/user-attachments/assets/bc0b3e2d-737c-4530-9332-e3697a8e3eb2)\
![image](https://github.com/user-attachments/assets/933e70bf-2c19-4391-ae09-0f1a4d3deb6a)\
**8. check the progress given below and answer the questions if given**\
![image](https://github.com/user-attachments/assets/e728cba6-3521-4757-b21d-5499846f48a7)\
**9. End the lab**
------------------------------------------------------------------------------------------------------------------------------------
========================================================================
------------------------------------------------------------------------------------------------------------------------------------
















