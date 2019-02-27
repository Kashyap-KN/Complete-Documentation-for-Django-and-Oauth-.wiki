# Documentation for OAuth implementation and usage

## The Plat 
- `Google`
- `Linkedin`
- `Facebook`

## Modules Used : 
- ****django-social-auth-app==3.1.0****
- ****social-auth-core==3.1.0****

## DJANGO SOCIAL OAUTH :

## OAuth :
OAuth is an open-standard authorization protocol or framework that describes how unrelated servers and services can safely allow authenticated acce ss to their assets without actually sharing the initial, related, single logon credential.
 
## How OAuth Works : 
 
### Example with gmail and a django app: 

Step 1: Django app requests a token from Gmail's authorization server.

Step 2: The gmail authorization server authenticates the resource owner and shows the user the consent page. (the user needs to login to gmail if they are not already logged-in)

Step 3: User grants the request for the app to access the gmail data.

Step 4: The gmail authorization server responds back with an access token.

Step 5: Django app calls the Gmail API with this access token.

Step 6: The Gmail resource server returns your contacts if the access token is valid. (The token will be verified by the Gmail resource server)


### Using Google OAuth in Django App : 
 1. The link for google developer site is
 
https://console.cloud.google.com/apis/dashboard

Click on Create project 

![](https://i.imgur.com/wMaalwc.png)

Click on Create

![](https://i.imgur.com/wqRzYyA.png)

2. Register Your App at the developer website and provide the url that requires oauth authentication as shown in the below image.
```
http://localhost:8000/auth/complete/google-oauth2/
```
Then click on create

![](https://i.imgur.com/IHkJPPM.png)


Then you will get Client ID and Client secret key for your app.

![](https://i.imgur.com/7C5orfo.jpg) 
     
3. Copy the Client ID and Secret Key in your "settings . py" file (For Example): 
```    
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY  ='44fd4145a8d85fda4ff1'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```
4. Add the following in "settings.py" of your Django Project: 
```
AUTHENTICATION_BACKENDS = (
'social_core.backends.open_id.OpenIdAuth',  # for Google authentication
'social_core.backends.google.GoogleOpenId',  # for Google authentication
'social_core.backends.google.GoogleOAuth2',  # for Google authentication
'django.contrib.auth.backends.ModelBackend',
)
```
5. Make sure to specify LOGIN_URL, LOGIN_REDIRECT URL in "settings . py". LOGIN_REDIRECT_URL will be used to redirect the user after authenticating from Django Login and Social Auth and dont forget to add login button in your app in the Front End.
``` 
LOGIN_URL = '/login'
LOGIN_REDIRECT_URL = '/'
```

6. We are done, Now go to the URL with the app you have registered.
```
http://localhost:8000/login
```
![](https://i.imgur.com/khqbvQh.png)
