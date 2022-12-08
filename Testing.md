## Testing strategy for React frontend
- Manual when deployed
- (Optional) GitHub action when branch is merged to Main

- Tools
    - Cypress
- Test cases(e2e)
    - Login
        - success because credentials are correct
    - Login and change header name and test text editor
        - success
    - Login and change login layout
        - success
    - Login, write some text and delete all sections
        - success



## Testing strategy for AWS API Gateway 
  - Manual when deployed
  - (Optional) GitHub action when branch is merged to Main

- Tools
  - python
  - pytest
  - requests

- Test cases
    - test get api
        - success because api is running
    - test post signup missing args fail
        - fails because missing arguments
    - test post signup email taken fail
        - fails because email is taken
    - test post signup user taken fail
        - fails because username is already taken
    - test post login missing args fail 
        - fails because email is not set
    - test post login wrong creds fail
        - fails because username and password are wrong
    - test post login success
        - succcess because username and password are correct
    - test post deleteaccount fail
        - fails because auth token is missing
    - test post loadpreviewsections fail
        - fails because lambda goes exception
    - test post loadpreviewcomponents fail
        - fails because lambda goes exception
    - test post deletesection fail
        - fails because operation is not authorized
    - test post save fail
        - fails because operation is not authorized
    - test updatepreviewstatus fail
        - fails because operation is not authorized