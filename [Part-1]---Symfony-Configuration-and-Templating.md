## Overview
This chapter will cover the first steps when creating a Symfony website. We will download and configure the Symfony Standard Distribution, create the Blog bundle and put together the main HTML templates. At the end of this chapter you will have configured a Symfony website that will be available via a local domain, eg `http://symblog.dev/`. The website will contain the main HTML structure of the blog along with some dummy content.

The following areas will be demonstrated in this chapter:
* Setting up a Symfony application
* Configuring a development domain
* Symfony Bundles
* Routing
* Controllers
* Templating with Twig

## Download and Setup
As stated above we will be using the Symfony Standard Distribution (version 3.3). This distribution comes complete with the Symfony core libraries and the most common bundles required to create websites. You can [Download](http://symfony.com/download) the Symfony framework from the Symfony website. As I don’t want to repeat the excellent documentation provided by the Symfony book, please refer to the [Installing and Configuring Symfony](https://symfony.com/doc/3.3/setup.html) chapter for detailed requirements. This will guide you through the process of which package to download, how to install the required vendors, and how to correctly permission folders.

#### Warning
> It is important to pay special attention to the [Setting up Permissions](http://symfony.com/doc/3.3/setup/file_permissions.html) section in the [Installation chapter](http://symfony.com/doc/3.3/setup.html#fixing-permissions-problems). This explains the various ways you should permission the app/cache and app/logs (Symfony 2) or the var/cache and var/logs (Symfony 3) folders so the web server user and command line user have write access to them.

## Creating a Development Domain
For the purpose of this tutorial we will be using the local domain `http://symblog.dev/`, however you can choose any domain you want. These instructions are specific to [Apache](http://httpd.apache.org/) and assume you already have Apache setup and running on your machine. If you are comfortable with setting up local domains, or use a different web server such as [nginx](http://nginx.org/) you can skip this section.

#### Note
> These steps were performed on the Linux distribution Fedora so path names, etc, may differ depending on your Operating System.

Lets begin by creating a virtual host with Apache. Locate the Apache configuration file and append the following settings, making sure to change the `DocumentRoot` and Directory paths accordingly. The location and name of the Apache configuration can vary a lot depending on your OS. In Fedora its located at `/etc/httpd/conf/httpd.conf`. You will need to edit this file with `sudo` privileges.

<pre>
# /etc/httpd/conf/httpd.conf

NameVirtualHost 127.0.0.1

&lt;VirtualHost 127.0.0.1&gt;
  ServerName symblog.dev
  DocumentRoot "/var/www/html/symblog.dev/web"
  DirectoryIndex app.php
  &lt;Directory "/var/www/html/symblog.dev/web"&gt;
    AllowOverride All
    Allow from All
  &lt;/Directory&gt;
&lt;/VirtualHost&gt;
</pre>

Next add a new domain to the bottom of the host file located at `/etc/hosts`. Again, you will need to edit this file with `sudo` privileges.

<pre>
# /etc/hosts
127.0.0.1     symblog.dev
</pre>

Lastly don’t forget to restart the Apache service. This will reload the updated configuration settings we have made.

<pre>
$ sudo service httpd restart
</pre>

#### Tip
> If you find yourself creating virtual domains all the time, you can simplify this process by using Dynamic virtual hosts

### Windows users (UwAmp)
_This section is not part of original tutorial._

On windows you can use any WAMP (Windows Apache MySQL Php) service. I ([smartin77](https://github.com/smartin77)) recommend to use [UwAmp](http://www.uwamp.com/en/). No need to install. Just unzip and run.

![UwAmp](https://i.imgur.com/6bgTNPC.jpg)

Click on button "Apache config"...

On opened view click to plus button beneath "Virtual Server" tab. There will be new virtual host added. Click on it and edit:
<pre>
Host IP: leave *
Port: for example 8000
Server name: localhost
</pre>
_project will be available on `http://localhost:8000`_

Document Root: path to your installation of symfony and folder /web inside it (for example: `c:/dev/sfprojects/symblog3/web/`)

#### Note
> You have to use slashes in paths instead backslashes you used to use in windows

Also click to plus button uder the "Folder:" and use this same path. Click on this path. New view labelled "Directory" will be opened and there set these options:
Check options Follow Symlinks, Includes, Indexes
Allow Override: All

After you confirm this setting apache will be restarted. And you can check project on Server name and Port address in your browser.

#### Note
> Please read UwAmp documentation how to setup php.ini (php_uwamp.ini) for UwAmp.

You should now be able to visit `http://symblog.dev/app_dev.php` or `http://localhost:8000/app_dev.php` depending on your preferred setup of virtual server.

![Symfony 3 welcome page](https://i.imgur.com/Vln5I61.jpg)

If this is your first visit to the Symfony welcome page, take some time to view the demo pages. Each demo page provides code snippets that demonstrate how each page works behind the scenes. [Demo pages](https://symfony.com/blog/introducing-the-symfony-demo-application) are no longer in standard Symfony bundle, but you can download it separatelly: https://symfony.com/blog/introducing-the-symfony-demo-application.

## Switch to DEV environment
As you may noticed we are starting browsing with `app_dev.php`.
You can find two starting files `app.php` and `app_dev.php` inside `/web` directory of our project. The `app.php` is for production (`prod`) environment and `app_dev.php` for development (`dev`) environment. In `/web` directory, where our server has its document root you can also find `.htaccess` file. There are no `index.html` or `index.php`, so server looks into `.htaccess` first and runs application as specified in this file.
If you want to switch to `dev` environment by default, you have to replace all `app.php` or `app\.php` declarations with `app_dev.php` or `app_dev\.php`.
You can now use `http://symblog.dev/` or `http://localhost:8000` in browser to see our application.

#### Warning
> Do not use .htaccess with app_dev.php on production!

#### Note
> You will also notice a toolbar at the bottom of the welcome screen. This is the developer toolbar and provides you will invaluable information about the state of the application. Information including the page execution time, memory usage, database queries, authentication state and much more can be viewed from this toolbar. By default the toolbar is only visible when running in the `dev` environment, as providing the toolbar in production would be a big security risk as it exposes a lot of the internals of your application. References to the toolbar will be made through this tutorial as we introduce new features.
By default Symfony framework is switched to `prod` environment without toolbar.

#### Tip
> I you want to avoid starting project from `/web` directory and you better want to use root of your project, put following .htaccess file to root of your project:
<pre>
&lt;IfModule mod_rewrite.c&gt;
        RewriteEngine On
        RewriteRule ^$ web/ [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteCond %{REQUEST_URI} !^web/
        RewriteRule ^(.*)$ web/$1
&lt;/IfModule&gt;
</pre>

## Configuring Symfony: Web Interface
The Symfony Installer checks if your system is ready to run Symfony applications. However, the PHP configuration for the command console can be different from the PHP web configuration. For that reason, Symfony provides a visual configuration checker. Access the following URL to check your configuration and fix any issue before moving on: 
`http://localhost:8000/config.php`

You can also set basic project settings in `app/config/parameters.yml` file.

#### Warning
> Project parameters file must not be added to project GIT repository for security reasons. By default in Symfony framework this file is already added to .gitignore.

Now you should be able to see default Symfony welcome screen again.

## Bundles: Symfony Building Blocks
[Bundles](https://symfony.com/doc/3.3/bundles.html) are the basic building block of any Symfony application, in fact the Symfony framework is itself a bundle. Bundles allow us to separate functionality to provide reusable units of code. They encapsulate the entire needs to support the bundles purpose including the controllers, the model, the templates, and the various resources such as images and CSS. We will create a bundle for our website in the namespace Blogger. If you are not familiar with namespaces in PHP you should spend some time reading up on them as they are heavily used in Symfony, everything is namespaced. See the Symfony autoloader for specific details on how Symfony achieves autoloading.

#### Tip
> A good understanding of namespaces can help eliminate common problems you may face when folder structures do not correctly map to namespace structures.

#### Notice
> In Symfony versions prior to 3.4, it was recommended to organize your own application code using bundles. This is no longer recommended and bundles should only be used to share code and features between multiple applications.

### Creating the bundle
To encapsulate the functionality for the blog we will create a Blog bundle. This will house all the required files and so could easily be dropped into another Symfony application. Symfony provides a number of tasks to assist us when performing common operations. One such task is the bundle generator.

To start the bundle generator run the following command. You will be presented with a number of prompts that allow you to configure the way the bundle is setup. The default for each prompt should be used.

```shell
$ php bin/console generate:bundle --namespace=Blogger/BlogBundle --format=yml
```
You can also use `--no-interaction` option to avoid prompts.

```shell
$ php bin/console generate:bundle --namespace=Blogger/BlogBundle --format=yml --no-interaction
```

Read more about [bundle generation](https://symfony.com/doc/current/bundles/SensioGeneratorBundle/commands/generate_bundle.html) in Symfony Documentation.

#### Notice
> Commands of Symfony lower than version 3 starts with `app/console`. From version 3 of Symfony commands are starting with `bin/console`

Upon completion of the generator Symfony will have constructed the basic bundle layout. A few important changes need to be noted here.

#### Tip
> You don’t have to use the generator tasks that Symfony provides, they are simply there to assist you. You could have manually created the Bundle folder structure and files. While it is not mandatory to use the generators, they do provide some benefits such as they are quick to use and perform all tasks required to get the bundle up and running. One such example is registering the bundle.

#### Notice
> From version 3.3.3 Symfony Bundle generator can return notice "Edit composer.json file and register namespace in `autoload` section". This [Symfony issue](https://github.com/sensiolabs/SensioGeneratorBundle/issues/555) you can fix:

```json
"autoload": {
        "psr-4": {
            "AppBundle\\": "src/AppBundle",
            "Blogger\\BlogBundle\\": "src/Blogger/BlogBundle/"
        },
        
    },
```
and run this command `composer dump-autoload` (or `php composer.phar dump-autoload` depending on setting of your systems commandline).

If you want to avoid manipulate for each bundle use this:

```json
"autoload": {
        "psr-4": {
            "": "src/"
        },
        
    },
```
#### Warnig
> Abovementioned example is not good idea for performance!

### Registering the bundle
Our new bundle BloggerBlogBundle has been registered in the Kernel located at app/AppKernel.php. Symfony requires us to register all bundles that the application needs to use. You will also notice that some bundles are only registered when in the dev or test environments. Loading these bundles in the prod (production) environment would introduce additional overhead for functionality that wouldn’t be used. The snippet below shows how the BloggerBlogBundle has been registered.

```php
// app/AppKernel.php
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
        // ..
            new Blogger\BlogBundle\BloggerBlogBundle(),
        );
        // ..

        return $bundles;
    }

    // ..
}
```

### Routing
The bundle routing has been imported into the applications main routing file located at `app/config/routing.yml`.

```yml
# app/config/routing.yml
blogger_blog:
    resource: "@BloggerBlogBundle/Resources/config/routing.yml"
    prefix:   /
```

The prefix option allows us to mount the entire `BloggerBlogBundle` routing with a prefix. In our case we have opted to mount at the default which is `/`. If for example you would like all routes to be prefixed with `/blogger` change the prefix to `prefix: /blogger`.

#### Default structure
Under the src directory the default bundle layout has been created. This starts at the top level with the `Blogger` folder which maps directly to the `Blogger` namespace we have created our bundle in. Under this we have the `BlogBundle` folder which contains the actual bundle. The contents of this folder will be examined as we work through the tutorial. If your familiar with MVC frameworks, some of the folders will be self explanatory.

#### The Default Controller
As part of the bundle generator, Symfony has created a default controller. We can run this controller by going to `http://symblog.dev/hello/symblog` (or `http://localhost:8000/hello/symblog` if you modified `.htaccess` file previously). You should see a simple greeting page. Try changing the symblog part of the URL to your name. We can examine at a high level how this page was generated.

#### Routed
The BloggerBlogBundle routing file located at src/Blogger/BlogBundle/Resources/config/routing.yml contains the following routing rule.

```yml
# src/Blogger/BlogBundle/Resources/config/routing.yml
blogger_blog_homepage:
    path:     /hello/{name}
    defaults: { _controller: BloggerBlogBundle:Default:index }
```

The routing is composed of a `path` (`pattern` was deprecated since Symfony 2.2.0) and a some default options. The path is checked against the URL, and the default options specify the controller to execute if the route matches. In the path /hello/{name}, the {name} placeholder will match any value as no specific requirements have been set. The route also doesn’t specify any culture, format or HTTP methods. As no HTTP methods have been set, requests from GET, POST, PUT, etc will all be eligible for path matching.

If the route meets all the specified criteria it will be executed by the `_controller` option in defaults. The _controller option specifies the Logical Name of the controller which allows Symfony to map this to a specific file. The above example will cause the `index` action in the `Default` controller located at `src/Blogger/BlogBundle/Controller/DefaultController.php` to be executed.

#### The Controller
The controller in this example is very simple. The `DefaultController` class extends the `Controller` class which provides some helpful methods such as the `render` method used below. As our route defines a placeholder it is passed into the action as the argument `$name`. The action does nothing more than call the `render` method specifying the `index.html.twig` template in the `BloggerBlogBundle` Default view folder to be rendered. The format of the template name is `bundle:controller:template`. In our example this is `BloggerBlogBundle:Default:index.html.twig` which maps to the `index.html.twig` template, in the `Default` views folder of the `BloggerBlogBundle`, or physically to the file `src/Blogger/BlogBundle/Resources/views/Default/index.html.twig`. Different variations of the template format can be used to render templates at different locations within the application and its bundles. We will see this later in the chapter.

We also pass over the `$name` variable to the template via the `array` options.

```php
<?php
// src/Blogger/BlogBundle/Controller/DefaultController.php

namespace Blogger\BlogBundle\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\Controller;

class DefaultController extends Controller
{
    public function indexAction($name)
    {
        return $this->render('BloggerBlogBundle:Default:index.html.twig', array('name' => $name));
    }
}
```

#### Notice
> You shouldn't use `BloggerBlogBundle:Default:index.html.twig`. Use `@BloggerBlog/Default/index.html.twig` instead. Because of better performance.

#### Tip
> If you want to use `BloggerBlogBundle:Default:index.html.twig` anyway, then check if you have templating engines set to `twig` in `config.yml`

```yml
# app/config/config.yml

framework:
    #...
    #serializer: { enable_annotations: true }
    templating:
        engines: ['twig']
    #...
```

#### Notice
> From Symfony version 3.4, the `DefaultController` is simpler and it only renders simple template with plain text.

### The Template (The View)
As you can see the template is very simple. It prints out Hello followed by the name argument passed over from the controller.

```twig
{# src/Blogger/BlogBundle/Resources/views/Default/index.html.twig #}
Hello {{ name }}!
```

#### Cleaning up
As we don’t need some of the default files created by the generator we can clean these up.

The controller file `src/Blogger/BlogBundle/Controller/DefaultController.php` can be deleted, along with the view folder and its content at `src/Blogger/BlogBundle/Resources/views/Default/`. Finally remove the route defined at `src/Blogger/BlogBundle/Resources/config/routing.yml`

If you have default Symfony bundle called `AppBundle`, you can also delete this bundle from `src/` folder, next from `app/config/routing.yml`, from `app/AppKernel.php` (remove whole `new AppBundle\AppBundle(),` row) and finally from `composer.json` file (if you explicitly mentioned AppBundle under PSR-4 autoloader).
Also look inside `app/config/services.yml`.

#### Tip
> If you are using some [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) such as [PhpStorm](https://www.jetbrains.com/phpstorm/), [IntelliJ IDEA](https://www.jetbrains.com/idea/) (with [PHP](https://plugins.jetbrains.com/plugin/9662-php-latest) and [Symfony](https://plugins.jetbrains.com/plugin/7219-symfony-plugin) plugin), [Eclipse](https://www.eclipse.org/downloads/) or [NetBeans](https://netbeans.org/) a development of your application can be easier, because such IDE can give you advice via various tooltips, mark misspelled namespaces and much more helpful actions. Good editor can also index whole project and allows us to search for wanted or unwanted pieces of code.

## Templating
We have 2 options by default when using Symfony for templating; [Twig](https://twig.symfony.com/) and PHP. You could of course use neither of these and opt for a different library. This is possible thanks to Symfony [Dependency Injection Container](http://symfony.com/doc/current/service_container.html). We will be using Twig as our templating engine for a number of reasons.

1. Twig is fast - Twig templates compile down to PHP classes so there is very little overhead to use Twig templates.
2. Twig is concise - Twig allows us to perform templating functionality in very little code. Compare this to PHP where some statements become very verbose.
3. Twig supports template inheritance - This is one of my personal favorites. Templates have the ability to extend and override other templates allowing children templates to change the defaults provided by their parents.
4. Twig is secure - Twig has output escaping enabled by default and even provides a sand boxed environment for imported templates.
5. Twig is extensible - Twig comes will a lot of common core functionality that you’d expected from a templating engine, but for those occasions where you need some extra bespoke functionality, Twig can be easily extended.

These are just some of the benefits of Twig. For more reasons why you should use Twig see the official [Twig](https://twig.symfony.com/) site.

### Layout Structure
As Twig supports template inheritance, we are going to use the [Three level inheritance](https://symfony.com/doc/current/templating/inheritance.html) approach. This approach allows us to modify the view at 3 distinct levels within the application, giving us plenty of room for customisations.

#### Main Template - Level 1
Lets start by creating our basic block level template for symblog. We need 2 files here, the template and the CSS. As Symfony supports [HTML5](http://diveintohtml5.info/) we will also be using it.

```twig
<!-- app/Resources/views/base.html.twig -->
<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html"; charset=utf-8" />
        <title>{% block title %}symblog{% endblock %} - symblog</title>
        <!--[if lt IE 9]>
            <script src="http://html5shim.googlecode.com/svn/trunk/html5.js"></script>
        <![endif]-->
        {% block stylesheets %}
            <link href='http://fonts.googleapis.com/css?family=Irish+Grover' rel='stylesheet' type='text/css'>
            <link href='http://fonts.googleapis.com/css?family=La+Belle+Aurore' rel='stylesheet' type='text/css'>
            <link href="{{ asset('css/screen.css') }}" type="text/css" rel="stylesheet" />
        {% endblock %}
        <link rel="shortcut icon" href="{{ asset('favicon.ico') }}" />
    </head>
    <body>

        <section id="wrapper">
            <header id="header">
                <div class="top">
                    {% block navigation %}
                        <nav>
                            <ul class="navigation">
                                <li><a href="#">Home</a></li>
                                <li><a href="#">About</a></li>
                                <li><a href="#">Contact</a></li>
                            </ul>
                        </nav>
                    {% endblock %}
                </div>

                <hgroup>
                    <h2>{% block blog_title %}<a href="#">symblog</a>{% endblock %}</h2>
                    <h3>{% block blog_tagline %}<a href="#">creating a blog in Symfony2</a>{% endblock %}</h3>
                </hgroup>
            </header>

            <section class="main-col">
                {% block body %}{% endblock %}
            </section>
            <aside class="sidebar">
                {% block sidebar %}{% endblock %}
            </aside>

            <div id="footer">
                {% block footer %}
                    Symfony2 blog tutorial - created by <a href="https://github.com/dsyph3r">dsyph3r</a>
                {% endblock %}
            </div>
        </section>

        {% block javascripts %}{% endblock %}
    </body>
</html>
```

#### Note
> There are 3 external files pulled into the template, 1 JavaScript and 2 CSS. The JavaScript file fixes the lack of HTML5 support in IE browsers pre version 9. The 2 CSS files import fonts from [Google Web font](https://fonts.google.com/).

This template marks up the main structure of our blogging website. Most of the template consists of HTML, with the odd Twig directive. Its these Twig directives that we will examine now.

We will start by focusing on the document HEAD. Lets look at the title:

```twig
<title>{% block title %}symblog{% endblock %} - symblog</title>
```

The first thing you’ll notice is the alien `{%` tag. Its not HTML, and its definitely not PHP. This is one of the 3 Twig tags. This tag is the Twig `Do something` tag. It is used to execute statements such as control statements and for defining block elements. A full list of [control structures](https://twig.symfony.com/doc/2.x/templates.html#control-structure) can be found in the Twig Documentation. The Twig block we have defined in the title does 2 things; It sets the block identifier to title, and provides a default output between the block and endblock directives. By defining a block we can take advantage of Twig’s inheritance model. For example, on a page to display a blog post we would want the page title to reflect the title of the blog. We can achieve this by extending the template and overriding the title block.

```twig
{% extends '::base.html.twig' %}

{% block title %}The blog title goes here{% endblock %}
```

In the above example we have extended the applications base template that first defined the title block. You’ll notice the template format used with the `extends` directive is missing the `Bundle` and the `Controller` parts, remember the template format is `bundle:controller:template`. By excluding the `Bundle` and the `Controller` parts we are specifiying the use of the application level templates defined at `app/Resources/views/`.

Next we have defined another title block and put in some content, in this case the blog title. As the parent template already contains a title block, it is overridden by our new one. The title would now output as ‘The blog title goes here - symblog’. This functionality provided by Twig will be used extensively when creating templates.

In the stylesheets block we are introduced to the next Twig tag, the `{{` tag, or the `Say something` tag.

```twig
<link href="{{ asset('css/screen.css') }}" type="text/css" rel="stylesheet" />
```

This tag is used to print the value of variable or expression. In the above example it prints out the return value of the `asset` function, which provides us with a portable way to link to the application assets, such as CSS, JavaScript, and images.

The `{{` tag can also be combined with filters to manipulate the output before printing.

```twig
{{ blog.created|date("d-m-Y") }}
```

For a full list of filters check the [Twig Documentation](https://twig.symfony.com/doc/2.x/templates.html#filters).

The last Twig tag, which we have not seen in the templates is the comment tag `{#`. Its usage is as follows:

```twig
{# The quick brown fox jumps over the lazy dog #}
```

No other concepts are introduced in this template. It provides the main layout ready for us to customise it as we need.

Next lets add some styles. Create a stylesheet at `web/css/screen.css` and add the following content. This will add styles for the main template.

```css
html,body,div,span,applet,object,iframe,h1,h2,h3,h4,h5,h6,p,blockquote,pre,a,abbr,acronym,address,big,cite,code,del,dfn,em,img,ins,kbd,q,s,samp,small,strike,strong,sub,sup,tt,var,b,u,i,center,dl,dt,dd,ol,ul,li,fieldset,form,label,legend,table,caption,tbody,tfoot,thead,tr,th,td,article,aside,canvas,details,embed,figure,figcaption,footer,header,hgroup,menu,nav,output,ruby,section,summary,time,mark,audio,video{border:0;font-size:100%;font:inherit;vertical-align:baseline;margin:0;padding:0}article,aside,details,figcaption,figure,footer,header,hgroup,menu,nav,section{display:block}body{line-height:1}ol,ul{list-style:none}blockquote,q{quotes:none}blockquote:before,blockquote:after,q:before,q:after{content:none}table{border-collapse:collapse;border-spacing:0}

body { line-height: 1;font-family: Arial, Helvetica, sans-serif;font-size: 12px; width: 100%; height: 100%; color: #000; font-size: 14px; }
.clear { clear: both; }

#wrapper { margin: 10px auto; width: 1000px; }
#wrapper a { text-decoration: none; color: #F48A00; }
#wrapper span.highlight { color: #F48A00; }

#header { border-bottom: 1px solid #ccc; margin-bottom: 20px; }
#header .top { border-bottom: 1px solid #ccc; margin-bottom: 10px; }
#header ul.navigation { list-style: none; text-align: right; }
#header .navigation li { display: inline }
#header .navigation li a { display: inline-block; padding: 10px 15px; border-left: 1px solid #ccc; }
#header h2 { font-family: 'Irish Grover', cursive; font-size: 92px; text-align: center; line-height: 110px; }
#header h2 a { color: #000; }
#header h3 { text-align: center; font-family: 'La Belle Aurore', cursive; font-size: 24px; margin-bottom: 20px; font-weight: normal; }

.main-col { width: 700px; display: inline-block; float: left; border-right: 1px solid #ccc; padding: 20px; margin-bottom: 20px; }
.sidebar { width: 239px; padding: 10px; display: inline-block; }

.main-col a { color: #F48A00; }
.main-col h1,
.main-col h2
    { line-height: 1.2em; font-size: 32px; margin-bottom: 10px; font-weight: normal; color: #F48A00; }
.main-col p { line-height: 1.5em; margin-bottom: 20px; }

#footer { border-top: 1px solid #ccc; clear: both; text-align: center; padding: 10px; color: #aaa; }
```

#### Bundle Template - Level 2
We now move onto creating the layout for the Blog bundle. Create a file located at `src/Blogger/BlogBundle/Resources/views/layout.html.twig` and add the following content.

```twig
{# src/Blogger/BlogBundle/Resources/views/layout.html.twig #}
{% extends '::base.html.twig' %}

{% block sidebar %}
    Sidebar content
{% endblock %}
```

At a first glance this template may seem a little simple, but its simplicity is the key. Firstly it extends the applications base template that we created earlier. Secondly it overrides the parent sidebar block with some dummy content. As the sidebar will be present on all pages of our blog it makes sense to perform the customisation at this level. You may ask why don’t we just put the customisation in the application template as it will be present on all pages. This is simple, the application knows nothing about the Bundle and shouldn’t. The Bundle should self contain all its functionality and rendering the sidebar is part of this functionality. OK, so why don’t we just place the sidebar in each of the page templates? Again this is simple, we would have to duplicate the sidebar each time we added a page. Further this level 2 template gives us the flexibility in the future to add other customisations that all children templates will inherit. For example, we may want to change the footer copy on all pages, this would be a great place to do this.

#### Page Template - Level 3
Finally we are ready for the controller layout. These layouts will commonly be related to a controller action, i.e., the blog show action will have a blog show template.

Lets start by creating the controller for the homepage and its template. As this is the first page we are creating we need to create the controller. Create the controller at `src/Blogger/BlogBundle/Controller/PageController.php` and add the following:

```php
<?php
// src/Blogger/BlogBundle/Controller/PageController.php

namespace Blogger\BlogBundle\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\Controller;

class PageController extends Controller
{
    public function indexAction()
    {
        return $this->render('BloggerBlogBundle:Page:index.html.twig');
    }
}
```

Now create the template for this action. As you can see in the controller action we are going to render the Page index template. Create the template at `src/Blogger/BlogBundle/Resources/views/Page/index.html.twig`.

```twig
{# src/Blogger/BlogBundle/Resources/views/Page/index.html.twig #}
{% extends 'BloggerBlogBundle::layout.html.twig' %}

{% block body %}
    Blog homepage
{% endblock %}
```

This introduces the final template format we can specify. In this example the template `BloggerBlogBundle::layout.html.twig` is extended where the `Controller` part of the template name is ommitted. By excluding the `Controller` part we are specifiying the use of the Bundle level template created at `src/Blogger/BlogBundle/Resources/views/layout.html.twig`.

Now lets add a route for our homepage. Update the Bundle routing config located at `src/Blogger/BlogBundle/Resources/config/routing.yml`.

```yml
# src/Blogger/BlogBundle/Resources/config/routing.yml
BloggerBlogBundle_homepage:
    path:  /
    defaults: { _controller: BloggerBlogBundle:Page:index }
    requirements:
        methods:  [GET]
```

Lastly we need to remove the default route for the Symfony welcome screen. Remove the `app` route at the bottom of the routing file located at `app/config/routing.yml`.

We are now ready to view our blogger template. Point your browser to `http://symblog.dev/` or `http://localhost:8000`.

![Symblog3 default page](https://i.imgur.com/ZzOu4zh.jpg)

You should see the basic layout of the blog, with the main content and sidebar reflecting the blocks we have overridden in the relevant templates.

## The About Page
The final task in this part of the tutorial will be creating a static page for the about page. This will demonstrate how to link pages together, and further enforce the Three Level Inheritance approach we have adopted.

### The Route
When creating a new page, one of the first tasks should be creating the route for it. Open up the `BloggerBlogBundle` routing file located at `src/Blogger/BlogBundle/Resources/config/routing.yml` and append the following routing rule.

```yml
BloggerBlogBundle_about:
    path:  /about
    defaults: { _controller: BloggerBlogBundle:Page:about }
    methods:  [GET]
```

### The Controller
Next open the `Page` controller located at `src/Blogger/BlogBundle/Controller/PageController.php` and add the action to handle the about page.

```php
public function aboutAction()
// src/Blogger/BlogBundle/Controller/PageController.php
class PageController extends Controller
{
    //  ..

    public function aboutAction()
    {
        return $this->render('BloggerBlogBundle:Page:about.html.twig');
    }
}
```

### The View
For the view, create a new file located at `src/Blogger/BlogBundle/Resources/views/Page/about.html.twig` and copy in the following content.

```twig
{# src/Blogger/BlogBundle/Resources/views/Page/about.html.twig #}
{% extends 'BloggerBlogBundle::layout.html.twig' %}

{% block title %}About{% endblock%}

{% block body %}
    <header>
        <h1>About symblog</h1>
    </header>
    <article>
        <p>Donec imperdiet ante sed diam consequat et dictum erat faucibus. Aliquam sit
        amet vehicula leo. Morbi urna dui, tempor ac posuere et, rutrum at dui.
        Curabitur neque quam, ultricies ut imperdiet id, ornare varius arcu. Ut congue
        urna sit amet tellus malesuada nec elementum risus molestie. Donec gravida
        tellus sed tortor adipiscing fringilla. Donec nulla mauris, mollis egestas
        condimentum laoreet, lacinia vel lorem. Morbi vitae justo sit amet felis
        vehicula commodo a placerat lacus. Mauris at est elit, nec vehicula urna. Duis a
        lacus nisl. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices
        posuere cubilia Curae.</p>
    </article>
{% endblock %}
```

The about page is nothing spectacular. Its only action is to render a template file with some dummy content. It does however bring us on to the next task.

### Linking the pages
We now have the about page ready to go. Have a look at `http://symblog.dev/about` or `http://localhost:8000/about` to see this. As it stands there is no way for a user of your blog to view the about page, short of typing in the full URL just like we did. As you’d expect Symfony provides both sides to the routing equation. It can match routes as we have seen, and can also generate URLs from these routes. You should always use the routing functions provided by Symfony. Never in your application should you be tempted to put the following.

```php
<a href="/contact">Contact</a>

<?php $this->redirect("/contact"); ?>
```

You may be wondering what’s wrong with this approach, it may be the way you always link your pages together. However, there are a number of problems with this approach.

1. It uses a hard link and ignores the Symfony routing system entirely. If you wanted to change the location of the contact page at any point you would have to find all references to the hard link and change them.
2. It will ignore your environment controllers. Environments is something we haven’t really explained yet but you have been using them. The `app_dev.php` front controller provides us access to our application in the `dev` environment. If you were to replace the `app_dev.php` with `app.php` you will be running the application in the `prod` environment. The significance of these environments will be explained further in the tutorial but for now it’s important to note that the hard link defined above does not maintain the current environment we are in as the front controller is not prepended to the URL.

The correct way to link pages together is with the `path` and `url` methods provided by Twig. They are both very similar, except the `url` method will provide us with absolute URLs. Lets update the main application template located at `app/Resources/views/base.html.twig` to link to the about page and homepage together.

```twig
<!-- app/Resources/views/base.html.twig -->
{% block navigation %}
    <nav>
        <ul class="navigation">
            <li><a href="{{ path('BloggerBlogBundle_homepage') }}">Home</a></li>
            <li><a href="{{ path('BloggerBlogBundle_about') }}">About</a></li>
            <li><a href="#">Contact</a></li>
        </ul>
    </nav>
{% endblock %}
```

Now refresh your browser to see the `Home` and `About` page links working as expected. This is the front controller I was explaining above, and as you can see the use of path has maintained it.

Finally lets update the logo links to redirect you back to the homepage. Update the template located at `app/Resources/views/base.html.twig`.

```twig
<!-- app/Resources/views/base.html.twig -->
<hgroup>
    <h2>{% block blog_title %}<a href="{{ path('BloggerBlogBundle_homepage') }}">symblog</a>{% endblock %}</h2>
    <h3>{% block blog_tagline %}<a href="{{ path('BloggerBlogBundle_homepage') }}">creating a blog in Symfony2</a>{% endblock %}</h3>
</hgroup>
```

## Conclusion
We have covered the basic areas with regards to a Symfony (3.x) application including getting the application configured and up and running. We have started to explore the fundamental concepts behind a Symfony application, including Routing and the Twig templating engine.

Next we will look at creating the Contact page. This page is slightly more involved than the About page as it allows users to interact with a web form to send us enquiries. The next chapter will introduce concpets including Validators and Forms.