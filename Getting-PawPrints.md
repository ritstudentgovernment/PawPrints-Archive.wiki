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