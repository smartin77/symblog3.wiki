## Overview
Now we have the basic HTML templates in places, its time to make one of the pages functional. We will begin with one of the simplest pages; The Contact page. At the end of this chapter you will have a Contact page that allows users to send the webmaster contact enquiries. These enquiries will be emailed to the webmaster.

The following areas will be demonstrated in this chapter:
1. Validators
2. Forms
3. Setting bundle configuration values

## Contact Page

###Routing
As with the about page we created in the last chapter, we will start by defining the contact page route. Open up the `BloggerBlogBundle` routing file located at `src/Blogger/BlogBundle/Resources/config/routing.yml` and append the following routing rule.

```yml
BloggerBlogBundle_contact:
    path:  /contact
    defaults: { _controller: BloggerBlogBundle:Page:contact }
    methods:  [GET]
```

