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
import json
import psycopg2
import os

def lambda_handler(event, context):
    print(event)
    #Check event for parameters, and their length, if they are not found raise error
    if not("userId" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    if len(event['userId'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    
    try:
        #Connect to the database
        conn = psycopg2.connect(
            host=os.environ['host'],
            database=os.environ['database'],
            user=os.environ['user'],
            password=os.environ['password']
        )
        cursor = conn.cursor()
        #If 'is_public' is found in event, update users public status
        if ("is_public" in event):
            print("is_public is " + str(event['is_public']))
            insert_query = "UPDATE users SET is_public=%s WHERE id=%s"
            cursor.execute(insert_query, (event['is_public'], event['userId']),)
            conn.commit()
        #If 'url' is found in event, update users preview url
        if ("url" in event):
            insert_query = "UPDATE users SET user_url=%s WHERE id=%s"
            cursor.execute(insert_query, (event['url'], event['userId']),)
            conn.commit()
    except Exception as e:
        print(e)
        response = {
            "statusCode": 401,
            "message": "Catastrophic error"
        }
        raise Exception(json.dumps(response))
    return {
        "message":"Preview status update successful"
    }

```

13. verifyEmail:  

```python
import json
import psycopg2
import os

def lambda_handler(event, context):
    
    #Check event for parameters, and their length, if they are not found raise error
    if not("userId" in event) or not("updateHash" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    if len(event['userId'])<=0 or len(event['updateHash'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    #Default response
    response = {
        "statusCode": 401,
        "message": "Catastrophic error while trying to update email"
    }
    
    try:
        #Connect to database
        conn = psycopg2.connect(
            host=os.environ['host'],
            database=os.environ['database'],
            user=os.environ['user'],
            password=os.environ['password']
        )
        cursor = conn.cursor()
        #Select user by id and email update hash
        postgreSQL_select_Query = "SELECT * FROM users WHERE id = %s AND update_hash=%s"
        cursor.execute(postgreSQL_select_Query, (event['userId'],event['updateHash']))
        user_records = cursor.fetchall()
        #If user not found, raise error
        if not user_records:
            raise Exception(json.dumps(response))
        #Update user's email and set pending email and pending email verificarion hash to null
        update_query = "UPDATE users SET email=%s,update_hash=%s,pending_email=%s WHERE id=%s"
        cursor.execute(update_query, (user_records[0][8], None, None, event['userId']),)
        conn.commit()
    except Exception as e:
        raise Exception(json.dumps(response))
    
    return {
        "message":"Email has been successfully updated"
    }
```

14. updatePassword:  

```python
import json
import psycopg2
import bcrypt
import os

def lambda_handler(event, context):
    
    #Check event for parameters, and their length, if they are not found raise error
    if not("userId" in event) or not("oldpassword" in event) or not("newpassword" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    if len(event['userId'])<=0 or len(event['oldpassword'])<=0 or len(event['newpassword'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    #Default response
    response = {
        "statusCode": 401,
        "message": "Catastrophic error while updating password"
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
        #Select user by id
        query = "SELECT * FROM users WHERE id=%s"
        cursor.execute(query, (event['userId'],))
        user = cursor.fetchall()
        #If user was not found raise error
        if not user:
            response = {
                "statusCode": 401,
                "message": "Catastrophic error, could not find user"
            }
            raise Exception(json.dumps(response))
        #Check if oldpassword and password hash match
        #If they match, salt and hash newpassword and store it in the database
        if bcrypt.checkpw(event['oldpassword'].encode(), user[0][3].encode()):
            pw = event['newpassword'].encode()
            salt = bcrypt.gensalt()
            hashed = bcrypt.hashpw(pw, salt)
            
            cursor = conn.cursor()
            insert_query = "UPDATE users SET password_hash=%s WHERE id=%s"
            cursor.execute(insert_query, (hashed.decode(), event['userId']),)
            conn.commit()
            return {
                "message":"Password updated"
            }
        response = {
                "statusCode": 401,
                "message": "User credentials do not match"
            }
        raise Exception(json.dumps(response))
    except:
        raise Exception(json.dumps(response))
    response = {
                "statusCode": 401,
                "message": "Lambda function did not properly return"
            }
    raise Exception(json.dumps(response))
```

15. updateEmail:  

```python
import json
import psycopg2
import yagmail
import uuid
import os

def lambda_handler(event, context):
    
    #Check event for parameters, and their length, if they are not found raise error
    if not("userId" in event) or not("newEmail" in event):
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    if len(event['userId'])<=0 or len(event['newEmail'])<=0:
        response = {
            "statusCode": 401,
            "message": "Missing arguments"
        }
        raise Exception(json.dumps(response))
    

    #Default response
    response = {
        "statusCode": 401,
        "message": "Catastrophic error while trying to update email"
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
        #Check if the new email is taken by someone already
        postgreSQL_select_Query = "SELECT * FROM users WHERE email=%s"
        cursor.execute(postgreSQL_select_Query, (event['newEmail'],))
        user_records = cursor.fetchall()
        if user_records:
            response = {
                "statusCode": 401,
                "message": "Account with this email already exists"
            }
            raise Exception(json.dumps(response))
        #Check if the new email is taken by a pending user already
        postgreSQL_select_Query = "SELECT * FROM pending_users WHERE email=%s"
        cursor.execute(postgreSQL_select_Query, (event['newEmail'],))
        user_records = cursor.fetchall()
        if user_records:
            response = {
                "statusCode": 401,
                "message": "Account with this email already exists"
            }
            raise Exception(json.dumps(response))
        #Create a hash that is used for verification
        verification_hash = uuid.uuid4().hex
        #Update users pending email and update hash with new values
        update_query = "UPDATE users SET update_hash=%s, pending_email=%s WHERE id=%s"
        cursor.execute(update_query, (verification_hash, event['newEmail'], event['userId']),)
        conn.commit()
        #Create a url for the user for email verification
        url = "https://main.dsbrm4nuc1jgz.amplifyapp.com/user/{}/verify-2/{}".format(event['userId'], verification_hash)
        contents = ["Please verify your email to update it: <a href={}>Here</a>".format(url)]
        #Send email
        yagmail.SMTP(os.environ['sender_email'],os.environ['sender_email_key']).send(event['newEmail'], 'Email update verification', contents)
        
    except:
        raise Exception(json.dumps(response))
    return {
        "message":"Check your email to verify updated email"
    }

```