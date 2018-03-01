So, you've installed PawPrints and now want to customize it to fit your college's color scheme and atmosphere. Have no fear, you can change a lot about the application without changing too much code.

## Colors

Changing the colors used throughout PawPrints is fairly straightforward. Most accenting colors are defined in a single function in *petitions/views* in the `colors()` function. Making modifications to these colors will update the colors used throughout the site, although there may be some elements that are missed.

To fix those colors edit the global css file located at *static/css* or the respective html file of the page you are trying to edit. Stray color codes may exist in the local stylesheets of each page.

## Upper Nav Bar

The upper navigation bar is a great place for links to other sites your organization has. Editing this bar must be done in code, but once it is updated in one file, *petitions/templates/header.html*, it will be updated throughout the entirety of the application.

## Landing Page Slideshow

The images displayed here are all defined in a Vue instance in *petitions/templates/index.html* named `slideshow_images`. Once you find that declaration you may change the images that are selected from. 

Changing the `sort_rank` to anything other than 0 will ensure it takes that place in the slideshow, if any image has a `sort_rank` of 0 it will be randomly assigned one. 

Modifying the `limit` parameter of the Vue instance will change how many images are loaded into your slideshow. These will be the images ordered starting with the lowest `sort_rank`.

## Default Petition Content

You may change the default content of petitions by modifying `PETITION_DEFAULT_TITLE` and `PETITION_DEFAULT_BODY` in *petitions/views.py*

## Sharing links

PawPrints can share petitions on various social media platforms, you just need to tell it what the main URL to share is. For us it is `pawprints.rit.edu` but this will need to be updated for your instance of the application. This javascript variable is defined as `url` in *petitions/templates/index.html*

You may also edit the platforms that you share to. To do this you update the `social` list in the Vue instance named `modalData` in the same *petitions/templates/index.html* page. You will need a link to an icon to display, and also the sharing link from the platform of your choice.