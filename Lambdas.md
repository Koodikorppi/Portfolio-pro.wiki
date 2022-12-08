These are the Lambda functions that functions as the projects backend:  
signUp:  
`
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
    `