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
As stated above we will be using the Symfony Standard Distribution. This distribution comes complete with the Symfony core libraries and the most common bundles required to create websites. You can Download the Symfony framework from the Symfony website. As I don’t want to repeat the excellent documentation provided by the Symfony book, please refer to the Installing and Configuring Symfony chapter for detailed requirements. This will guide you through the process of which package to download, how to install the required vendors, and how to correctly permission folders.

### Warning
> It is important to pay special attention to the [Setting up Permissions](http://symfony.com/doc/current/setup/file_permissions.html) section in the [Installation chapter](http://symfony.com/doc/current/setup.html#configuration-and-setup). This explains the various ways you should permission the app/cache and app/logs (Symfony 2) or the var/cache and var/logs (Symfony 3) folders so the web server user and command line user have write access to them.