These are the Lambda functions that functions as the projects backend:  

1. signUp:  

```python
import json
import psycopg2
import jwt
import uuid
import bcrypt
import yagmail
import datetime
import os

def lambda_handler(event, context):
    #Check the event for username, email, and password. If they are not found in the event, or if they are an empty string, raise error
    if not("username" in event) or not("password" in event) or not("email" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    
    if len(event['email'])<=0 or len(event['username'])<=0 or len(event['password'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    
    response = {
        "statusCode": 401,
        "message": "Catastrophic error"
    }
    try:
        #Connect to the Postgresql database
        conn = psycopg2.connect(
            host=os.environ['host'],
            database=os.environ['database'],
            user=os.environ['user'],
            password=os.environ['password']
        )
        cursor = conn.cursor()
        #Check that username is not taken by another user that is pending email verification
        postgreSQL_select_Query = "SELECT * FROM pending_users WHERE username=%s"
        cursor.execute(postgreSQL_select_Query, (event['username'],))
        user_records = cursor.fetchall()
        #If username is taken by another user check the pending users creation date, if 10 minutes has passed, delete pending user
        #If 10 minutes has not passed since user creation date, raise error
        if user_records:
            if datetime.datetime.now(datetime.timezone.utc) - user_records[0][4] > datetime.timedelta(minutes=10):
                delete_query = "DELETE FROM pending_users WHERE id = %s"
                cursor.execute(delete_query, (str(user_records[0][0]),))
                conn.commit()
            else:
                response = {
                    "statusCode": 401,
                    "message": "Account with this username is already pending, check your email"
                }
                raise Exception(json.dumps(response))
        #Check that email is not taken by another user that is pending email verification
        postgreSQL_select_Query = "SELECT * FROM pending_users WHERE email=%s"
        cursor.execute(postgreSQL_select_Query, (event['email'],))
        user_records = cursor.fetchall()
        #If email is taken by another user check the pending users creation date, if 10 minutes has passed, delete pending user
        #If 10 minutes has not passed since user creation date, raise error
        if user_records:
            if datetime.datetime.now(datetime.timezone.utc) - user_records[0][4] > datetime.timedelta(minutes=10):
                delete_query = "DELETE FROM pending_users WHERE id = %s"
                cursor.execute(delete_query, (str(user_records[0][0]),))
                conn.commit()
            else:
                response = {
                    "statusCode": 401,
                    "message": "Account with this email is already pending, check your email"
                }
                raise Exception(json.dumps(response))
        #Check that username is not taken by another user, if it is taken raise error
        postgreSQL_select_Query = "SELECT * FROM users WHERE username=%s"
        cursor.execute(postgreSQL_select_Query, (event['username'],))
        user_records = cursor.fetchall()
        if user_records:
            response = {
                "statusCode": 401,
                "message": "Username taken"
            }
            raise Exception(json.dumps(response))
        #Check that email is not taken by another user, if it is taken raise error
        postgreSQL_select_Query = "SELECT * FROM users WHERE email=%s"
        cursor.execute(postgreSQL_select_Query, (event['email'],))
        user_records = cursor.fetchall()
        if user_records:
            response = {
                "statusCode": 401,
                "message": "Email taken"
            }
            raise Exception(json.dumps(response))
        # create uuid for user, check if it already exists, if it does make a new one until it doesn't exist (redundant, since chance of collision is minimal)
        id = str(uuid.uuid4())
        postgreSQL_select_Query = "SELECT * FROM pending_users WHERE id=%s"
        cursor.execute(postgreSQL_select_Query, (id,))
        user_records = cursor.fetchall()
        while user_records:
            id = str(uuid.uuid4())
            postgreSQL_select_Query = "SELECT * FROM pending_users WHERE id=%s"
            cursor.execute(postgreSQL_select_Query, (id,))
            user_records = cursor.fetchall()
        #Salt and hash password
        pw = event['password'].encode()
        salt = bcrypt.gensalt()
        hashed = bcrypt.hashpw(pw, salt)
        #Create hash used in email verification
        verification_hash = uuid.uuid4().hex
    except:
        raise Exception(json.dumps(response))
    try:
        #Insert user into database as a user that needs email verification
        insert_query = "INSERT INTO pending_users (id, username, email, password_hash, created_at, verification) VALUES (%s,%s,%s,%s,NOW(),%s)"
        insert = (id,event['username'],event['email'], hashed.decode(), verification_hash)
        cursor.execute(insert_query, insert)
        conn.commit()
    except:
        response = {
            "statusCode": 401,
            "message": "Catastrophic error while creating user"
        }
        raise Exception(json.dumps(response))
    try:
        #Send email with verification link
        url = "https://main.dsbrm4nuc1jgz.amplifyapp.com/user/{}/verify-1/{}".format(id, verification_hash)
        contents = ["Please verify your email to access the service via the following link: <a href={}>Here</a>".format(url)]
        yagmail.SMTP(os.environ['sender_email'],os.environ['sender_email_key']).send(event['email'], 'Signup email from Portfolio Pro', contents)
    except:
        response = {
            "statusCode": 401,
            "message": "Catastrophic error while sending email"
        }
        raise Exception(json.dumps(response))
    
    return {
        "message":"Successfully created user and sent email"
    }


```

2. logIn:  

```python
import json
import psycopg2
import jwt
import bcrypt
import os

def lambda_handler(event, context):
    #Check for username and password in event, if they arent in event or they are an empty string raise error
    if not("username" in event) or not("password" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    if len(event['username'])<=0 or len(event['password'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    response = {
        "statusCode": 401,
        "message": "Catastrophic error"
    }
    try:
        #Connect to the database
        conn = psycopg2.connect(
            host=os.environ['host'],
            database=os.environ['database'],
            user=os.environ['user'],
            password=os.environ['password']
        )
        cursor = conn.cursor()
        #Check if the user has verified their account by email, if they haven't, prompt them to check their email for the verification link by raising an error
        verification_query = "SELECT * FROM pending_users WHERE username =%s"
        cursor.execute(verification_query, (event['username'],))
        unverified_user = cursor.fetchall()
        if unverified_user:
            response = {
                "statusCode": 401,
                "message": "User verification is in progress, please check your email for the link."
            }
            raise Exception(json.dumps(response))
        #Select user from users table by username
        query = "SELECT * FROM users WHERE username=%s"
        cursor.execute(query, (event['username'],))
        user = cursor.fetchall()
        #If user does not exist raise error
        if(len(user) == 0):
            response = {
                "statusCode": 401,
                "message": "Could not identify user, credetials might be wrong"
            }
            raise Exception(json.dumps(response))
        #Compare password hash to the password in event, if they do not match raise error
        if not bcrypt.checkpw(event['password'].encode(), user[0][3].encode()):
            response = {
                "statusCode": 401,
                "message": "Could not identify user, credetials might be wrong"
            }
            raise Exception(json.dumps(response))
        #Create a JWT token that is used to check if user is logged in in frontend
        token = jwt.encode({"userId": user[0][0], "email": user[0][2]}, os.environ['JWT_KEY'], algorithm='HS256')
    except:
        raise Exception(json.dumps(response))
    return {
        'token': token,
        'userId': user[0][0],
        "public": user[0][5],
        'userUrl': user[0][6]
    }

``` 

3. loadPreviewComponents:  

```python

```

4. loadPreviewSections:  

```python

```

5. verifyPendingUser:  

```python

```

6. savePortfolio:  

```python

```

7. loadSections:  

```python

```

8. loadComponents:  

```python

```

9. deleteSection:  

```python

```

10. deleteAccount:  

```python

```

11. getSignedUrl:  

```python

```

12. updatePreviewStatus:  

```python

```

13. verifyEmail:  

```python

```

14. updatePassword:  

```python

```

15. updateEmail:  

```python

```