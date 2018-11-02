## **IN PROGRESS**

The following guide will outline steps to deploy and use PawPrints for your school or organization.
This guide assumes that you have a machine to deploy to and are using nginx.

## Prerequisites 
Follow the [installation guide](https://github.com/ritstudentgovernment/PawPrints/wiki/Installation)

## Configuring
### env file
As mentioned in the installation guide, after you get the code you must copy ```template.env``` to ```.env```. This file specifies many of the configurations needed to run the app.

```SECRET_KEY```: This is used by the Django framework, make sure you generate a long key and do not share it.

```SERVER_ENV```: This is used to configure the app for a specific environment. The three options are prod, stage, and local. If you are testing locally set it to local, it will enable displaying the stacktrace if an error is encountered. Otherwise set it to prod to prevent leaking credentials.

```DB_XYZ```: These are used for setting the db credentials. Using the default values is fine.

```EMAIL_XYZ```: These credentials are used by the app to send emails to users when a petition gets a response, approval, ...etc

```GOOGLE_ANALYTICS```: If you plan to use Google analytics, place your analytics property id 

All other variables can be left as their default value.

## Authentication
PawPrints is designed to use Shibboleth SSO for authentication. You will have to modify both ```saml/advanced_settings.json``` and ```saml/settings.json``` to use your organizations idp. You will then have to modify ```auth/auth_backend.py``` to use the correct attribute values for your organization and correctly store the Django user object with the correct data.
Metadata is located at the ```/saml``` endpoint.

Currently there is no support for any other authentication method, but since PawPrints is heavily coupled with Django User authentication, it would be straightforward to implement a custom authentication backend and add it to the application. 

## UI configurations
### config.yml
The ```config.yml``` file contains configurations for text and images that are used throughout the app. Change all of these to fit your organizations requirements.
### Images
All images should be stored in ```static/images```. When using this app make sure you generate all the necessary icons and files (```browserconfig.xml```, ```manifest.json```). Ensure ```config.yml``` is updated with the correct names for the images.

## Running
Once you have all of the following setup, you can run the app. Simply run ```docker-compose up -d``` which should bring up the application in the background. For more details information, see [installation](https://github.com/ritstudentgovernment/PawPrints/wiki/Installation) and the [FAQs](https://github.com/ritstudentgovernment/PawPrints/wiki/FAQs).
## Generate Tags
Once you have the app is running, you will want to generate the tags that you defined in ```config.yml```. To generate the tags, simply run ```docker exec -it pawprints_web_1 python manage.py createtags```. This will put the tags into the database.
## Create initial Admin
You will want to create an admin so that you can add other staff and admins from inside the app. You will first have to log into the app with the account you would like to become admin. After logging in, run ```docker exec -it pawprints_web_1 python manage.py createadmin <email_address>```. This will set that user as an admin. From this point on, you can add admins and staff members from within the app in the Admin Panel located at ```https://yoururl.com/profile/manage/staff```