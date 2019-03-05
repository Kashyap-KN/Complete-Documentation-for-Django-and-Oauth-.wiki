# Documentation for OAuth implementation and usage

## Adding OAuth for New Domains if App Already created 

For Example to add ****`clinical-trials.servers.nferx.com`****

Note : For Creating a New app, refer to the later part of the documenatation.

****To add the domain to support Google authentication****

****Credentials****

`Email` : 

`Password` : 


****Step 1****

Go to this URL and click on the Project

https://console.developers.google.com/apis/credentials


****Step 2****

Add the URL in Authorized orgins and and redirect URLS

Under Authorized Javascript Origins , Add the Following
```
https://clinical-trials.servers.nferx.com
```
Under Authorized redirect URL , Add the Following
```
http://clinical-trials.servers.nferx.com/complete/google-oauth2/

```
****Step 3****

Add the `AUTHENTICATION BACKENDS` in `settings.py`
```
AUTHENTICATION_BACKENDS = (
'social_core.backends.open_id.OpenIdAuth',  # for Google authentication
'social_core.backends.google.GoogleOpenId',  # for Google authentication
'social_core.backends.google.GoogleOAuth2',  # for Google authentication
'django.contrib.auth.backends.ModelBackend',
)

SOCIAL_AUTH_PIPELINE = ( 
    'social_core.pipeline.social_auth.social_details',
    'social_core.pipeline.social_auth.social_uid',
    'social_core.pipeline.social_auth.social_user',
    'social_core.pipeline.user.get_username',
    'app.views.social_auth.process_login',
)
```

****Step 4:****

Add the `Client ID` and `Secret Key` in `local_settings.py`

```
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY  ='44fd4145a8d85fda4ff1'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```

****Step 5:****

Restart Supervisor using the following command

```
sudo supervisorctl restart clinical_trails
```

### To add the domain to support Linkedin authentication

****Credentials****

`Email`: 

`Password` : 


****Step 1****

Go to this URL and click on the your app. Then Select Auth in Upper ToolBar

https://www.linkedin.com/developers/apps/


****Step 2****

Add the URL in redirect URLS

Under redirect URL , Add the Following

```
http://clinicals-trials.servers.nferx.com/complete/linkedin-oauth2/

```
****Step 3****

Add the `AUTHENTICATION BACKENDS` in `settings.py`
```
AUTHENTICATION_BACKENDS = (
'social_core.backends.linkedin.LinkedinOAuth2',  # for LinkedIn authentication 
'django.contrib.auth.backends.ModelBackend',
)

SOCIAL_AUTH_PIPELINE = ( 
    'social_core.pipeline.social_auth.social_details',
    'social_core.pipeline.social_auth.social_uid',
    'social_core.pipeline.social_auth.social_user',
    'social_core.pipeline.user.get_username',
    'app.views.social_auth.process_login',
)
```

****Step 4:****

Add the `Client ID` and `Secret Key` in `local_settings.py`

```
SOCIAL_AUTH_LINKEDIN_OAUTH2_KEY  ='44fd4145a8d85fda4ff1'
SOCIAL_AUTH_LINKEDIN_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```

****Step 5:****

Restart Supervisor using the following command

```
sudo supervisorctl restart clinical_trails
```

## Creating a New App for Social Login 

## Install django social auth to support OAuth in backend
```
pip install django-social-auth-app==3.1.0
```

****Due to change in google and linkedin api version changes we need to install social-auth-core****

```
pip install social-auth-core==3.0.0 
```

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



# Using Google OAuth in Django App :

****Login Credentials for Google:****

`email` : abc@abc.com

`password` : password 

### STEP 1 

****The link for google developer site is****

https://console.cloud.google.com/apis/dashboard

### STEP 2
****Click on Create project****

![](https://i.imgur.com/wMaalwc.png)

### STEP 3
****Click on Create****

![](https://i.imgur.com/wqRzYyA.png)

### STEP 4 

****Register Your App at the developer website and provide the url that requires oauth authentication as shown in the below image.Then click on create****

```
https://domain.nferx.com/complete/google-oauth2/
```

![](https://i.imgur.com/IHkJPPM.png)


### STEP 5
****Then you will get Client ID and Client secret key for your app.****

![](https://i.imgur.com/7C5orfo.jpg) 

### STEP 6
     
****Copy the Client ID and Secret Key in your "settings . py" file (For Example):****
``` 
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY  ='44fd4145a8d85fda4ff1'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```

### STEP 7

****Add the following in "settings.py" of your Django Project:****

```
AUTHENTICATION_BACKENDS = (
'social_core.backends.open_id.OpenIdAuth',  # for Google authentication
'social_core.backends.google.GoogleOpenId',  # for Google authentication
'social_core.backends.google.GoogleOAuth2',  # for Google authentication
'django.contrib.auth.backends.ModelBackend',
)

SOCIAL_AUTH_PIPELINE = ( 
    'social_core.pipeline.social_auth.social_details',
    'social_core.pipeline.social_auth.social_uid',
    'social_core.pipeline.social_auth.social_user',
    'social_core.pipeline.user.get_username',
    'app.views.social_auth.process_login',
)
```

### STEP 8

****Make sure to specify LOGIN_URL, LOGIN_REDIRECT URL in "settings . py". LOGIN_REDIRECT_URL will be used to redirect the user after authenticating from Django Login and Social Auth and dont forget to add login button in your app in the Front End.****

``` 
LOGIN_URL = '/login'
LOGIN_REDIRECT_URL = '/'
```

### STEP 9
****We are done, Now go to the URL with the app you have registered.****
```
https://domain.nferx.com/login/google-oauth2/
```
![](https://i.imgur.com/khqbvQh.png)



# Setting up Linkedin OAuth in Django App : 

****Login Credentials for Linkedin:****

`email` : abc@abc.com

`password` : password

### STEP 1

****The link for linkedin developer site is****

Ref : https://www.linkedin.com/developers/         

### STEP 2

****Click on Create app****

![](https://i.imgur.com/QEgppvr.png)

### STEP 3

****Provide the Information Regarding the App.****

![](https://i.imgur.com/CAqcdGR.png)

### STEP 4

****Select Auth in the upper toolbar.****

![](https://i.imgur.com/UQPuF6R.png)

### STEP 5

****Add the redirect urls for your site as shown below****

```
https://domain.nferx.com/complete/linkedin-oauth2/
```

![](https://i.imgur.com/ASwQoXk.png)

### STEP 6

****Also you will be provided with the client ID and secret key for you App.****

![](https://i.imgur.com/PAC0IeK.png)
        
### STEP 7

****Copy the Client ID and Secret Key provided in your "settings . py" file (For Example):****

```
SOCIAL_AUTH_LINKEDIN_OAUTH2_KEY = '123dshuchcds7678ds'
SOCIAL_AUTH_LINKEDIN_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```
### STEP 8

****Add the following in "settings . py" of your Django Project:****

```
AUTHENTICATION_BACKENDS = (
'social_core.backends.linkedin.LinkedinOAuth2',  # for LinkedIn authentication 
'django.contrib.auth.backends.ModelBackend',
)

SOCIAL_AUTH_PIPELINE = ( 
    'social_core.pipeline.social_auth.social_details',
    'social_core.pipeline.social_auth.social_uid',
    'social_core.pipeline.social_auth.social_user',
    'social_core.pipeline.user.get_username',
    'app.views.social_auth.process_login',
)
```

### STEP 9

****Make sure to specify LOGIN_URL, LOGIN_REDIRECT URL in "settings . py". LOGIN_REDIRECT_URL will be used to redirect the user after authenticating from Django Login and Social Auth and dont forget to add login button in your app in the Front End.****

```
LOGIN_URL = '/login'
LOGIN_REDIRECT_URL = '/'
```

### STEP 10
****We are done, Now go to the URL with the app you have registered.****

```
https://domain.nferx.com/login/linkedin-oauth2/
```

![](https://i.imgur.com/43dZzQb.png)




# Using Facebook OAuth in Django App : 

****Login Credentials for Facebook:****

`email` : abc@abc.com

`password` : password

### STEP 1

****The link for facebook developer site is****

https://developers.facebook.com/

### STEP 2

****Click on My apps in top right hand corner****

![](https://i.imgur.com/IOyodJE.png)

### STEP 3

****Click on Add new app****

![](https://i.imgur.com/6kCqnBh.png)

### STEP 4

****Add the app name and your email address****

![](https://i.imgur.com/AgkAZ1h.png)

### STEP 5

****Add the details regarding your project****

![](https://i.imgur.com/faoC5SM.png)

### STEP 6

****Under Settings click advanced add the following****

![](https://i.imgur.com/ZQyJmkG.png)

### STEP 7

****Then under facebook login in settings add the following****

![](https://i.imgur.com/3trROPG.png)
     
### STEP 8

****Copy the Client ID and Secret Key in your "settings . py" file (For Example):****
```    
SOCIAL_AUTH_FACEBOOK_KEY = ""
SOCIAL_AUTH_FACEBOOK_SECRET = ""
```
### STEP 9

****Add the following in "settings.py" of your Django Project:****
```
AUTHENTICATION_BACKENDS = (
'social_core.backends.open_id.OpenIdAuth',  # for Google authentication
'social_core.backends.facebook.FacebookOAuth2',
'django.contrib.auth.backends.ModelBackend',
)

SOCIAL_AUTH_PIPELINE = ( 
    'social_core.pipeline.social_auth.social_details',
    'social_core.pipeline.social_auth.social_uid',
    'social_core.pipeline.social_auth.social_user',
    'social_core.pipeline.user.get_username',
    'app.views.social_auth.process_login',
)
```

### STEP 10

****Make sure to specify LOGIN_URL, LOGIN_REDIRECT URL in "settings . py". LOGIN_REDIRECT_URL will be used to redirect the user after authenticating from Django Login and Social Auth and dont forget to add login button in your app in the Front End.****
``` 
LOGIN_URL = '/login'
LOGIN_REDIRECT_URL = '/'
```

### STEP 11

****We are done, Now go to the URL with the app you have registered.****
```
https://domain.nferx.com/login/facebook
```
![](https://i.imgur.com/BNTj4xM.png)

****Note :**** 
- ****Facebook supports only `HTTPS`. It does not support `HTTP`.****
- ****Facebook app will work in production only if privacy policy url is updated in basic settings.****


****For Better Understanding of Social Auth Ecosystem ,Please refer to the below resources****
- ****[Python Social Auth Documentation](https://python-social-auth.readthedocs.io/en/latest/)****
- ****[Python Social Auth - Github Repo](https://github.com/python-social-auth)****