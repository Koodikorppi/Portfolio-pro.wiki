Backend goes here
Lamda + API Gateway

The project is done using serverless methods. 
Project uses AWS API Gateway REST API to call Lambda functions that interact with RDS Postgresql database and S3 Bucket.

![image](https://user-images.githubusercontent.com/74126066/206323456-ecd457a1-97d1-4cba-bbb3-a36257846700.png)


Full overview of the API paths.

![image](https://user-images.githubusercontent.com/74126066/206320906-8cd80296-dcc7-498a-9c2e-e9dc1941aa89.png)

AWS API Gateway address: [https://x4hw8n8xca.execute-api.eu-north-1.amazonaws.com/prod](https://x4hw8n8xca.execute-api.eu-north-1.amazonaws.com/prod)  
All commented Lambda code is on the Lambdas page.


These API endpoints do not need authorization:  
Api call to /signup invokes the Lambda signUp. This is a POST call with parameters email, password, username. It returns either 200 or 401 response.

Api call to /login invokes the Lambda logIn. This is a POST call with parameters username, password. It returns either 200 or 401 response.

Api call to /login invokes the Lambda logIn. This is a POST call with parameters username, password. It returns either 200 or 401 response.

Api call to /loadpreviewcomponents invokes the Lambda loadPreviewComponents . This is a POST call with parameters url, sectionId. It returns either 200 or 401 response.

Api call to /loadpreviewsections invokes the Lambda loadPreviewSections . This is a POST call with parameters url. It returns either 200 or 401 response.

Api call to /user/verify invokes the Lambda verifyPendingUser. This is a POST call with parameters id, verification. It returns either 200 or 401 response.

These API endpoints need authorization:  
Api call to /user/save invokes the Lambda savePortfolio. This is a POST call with parameters id, userId, name, layout, background, position, data[{ slotid, posid, type, value }]. It returns either 200 or 401 response.