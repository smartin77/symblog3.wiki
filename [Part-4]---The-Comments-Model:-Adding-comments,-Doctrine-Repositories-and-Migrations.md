## Overview
This chapter will build on the blog model we defined in the previous chapter. We will create the comment model, which will handle comments for blog posts. We will be introduced to creating relationships between models, as a blog post can contain many comments. We will use the Doctrine 2 QueryBuilder and Doctrine 2 Repository classes to retrieve entities from the database. The concept of Doctrine 2 Migrations will also be explored which provide a programmatic way to deploy changes to the database. At the end of this chapter you will have created the comment model and linked it together with the blog model. We will also have created the homepage, and provided the ability for users to submit comments for a blog post.

## The Homepage
We will begin this chapter by building the homepage. In true blogger fashion it will display snippets of each blog post, ordered from newest to oldest. The full blog post will be available via links to the blog show page. As we have already built the route, controller and view for the homepage we can simply update these.

### Retrieving the blogs: Querying the model
In order to display the blogs, we need to retrieve them from the database. Doctrine 2 provides the [Doctrine Query Language](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/dql-doctrine-query-language.html) (DQL) and a [QueryBuilder](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/query-builder.html) to achieve this (You can also run raw SQL through Doctrine 2 but this method is discouraged as it takes away the database abstraction Doctrine 2 gives us). We will use the `QueryBuilder` as it provides a nice object oriented way for us to generate DQL, which we can use to query the database. Let’s update the `index` action of the `Page` controller located at `src/Blogger/BlogBundle/Controller/PageController.php` to pull the blogs from the database.

```php
// src/Blogger/BlogBundle/Controller/PageController.php
class PageController extends Controller
{
    public function indexAction()
    {
        $em = $this->getDoctrine()
                   ->getEntityManager();

        $blogs = $em->createQueryBuilder()
                    ->select('b')
                    ->from('BloggerBlogBundle:Blog',  'b')
                    ->addOrderBy('b.created', 'DESC')
                    ->getQuery()
                    ->getResult();

        return $this->render('BloggerBlogBundle:Page:index.html.twig', array(
            'blogs' => $blogs
        ));
    }

    // ..
}
```

We begin by getting an instance of the `QueryBuilder` from the `EntityManager`. This allows us to start constructing the query using the many methods the `QueryBuilder` provides. The full list of available methods is available via the `QueryBuilder` documentation. A good place to start is with the [helper methods](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/query-builder.html#high-level-api-methods). These are the methods we use, such as `select()`, `from()` and `addOrderBy()`. As with previous interactions with Doctrine 2, we can use the short hand notation to reference the `Blog` entity via `BloggerBlogBundle:Blog` (remember this is the same as doing `Blogger\BlogBundle\Entity\Blog`). When we have finished specifying the criteria for the query, we call the `getQuery()` method which returns a `DQL` instance. We are not able to get results from the `QueryBuilder` object, we must always convert this to a `DQL` instance first. The `DQL` instance provides the `getResult()` method that returns a collection of `Blog` entities. We will see later that the `DQL` instance has a number of methods for returning results including `getSingleResult()` and `getArrayResult()`.

### The View
Now we have a collection of `Blog` entities we need to display them. Replace the content of the homepage template located at `src/Blogger/BlogBundle/Resources/views/Page/index.html.twig` with the following.

```twig
{# src/Blogger/BlogBundle/Resources/views/Page/index.html.twig #}
{% extends 'BloggerBlogBundle::layout.html.twig' %}

{% block body %}
    {% for blog in blogs %}
        <article class="blog">
            <div class="date"><time datetime="{{ blog.created|date('c') }}">{{ blog.created|date('l, F j, Y') }}</time></div>
            <header>
                <h2><a href="{{ path('BloggerBlogBundle_blog_show', { 'id': blog.id }) }}">{{ blog.title }}</a></h2>
            </header>

            <img src="{{ asset(['images/', blog.image]|join) }}" />
            <div class="snippet">
                <p>{{ blog.blog(500) }}</p>
                <p class="continue"><a href="{{ path('BloggerBlogBundle_blog_show', { 'id': blog.id }) }}">Continue reading...</a></p>
            </div>

            <footer class="meta">
                <p>Comments: -</p>
                <p>Posted by <span class="highlight">{{blog.author}}</span> at {{ blog.created|date('h:iA') }}</p>
                <p>Tags: <span class="highlight">{{ blog.tags }}</span></p>
            </footer>
        </article>
    {% else %}
        <p>There are no blog entries for symblog</p>
    {% endfor %}
{% endblock %}
```