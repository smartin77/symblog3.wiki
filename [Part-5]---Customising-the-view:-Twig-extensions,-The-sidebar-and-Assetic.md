## Overview
This chapter will continue to build on the frontend of symblog. We will tweak the homepage to display information regarding comments for a blog post along with addressing SEO by adding the blog title to the URL. We will also begin work on the sidebar to add 2 common blog components; The Tag Cloud and the Latest Comments. We will explore the various environments in Symfony and learn how to run symblog in the production environment. The Twig templating engine will be extended to provide a new filter, and we introduce Assetic to manage the website asset files. At the end of this chapter you will have integrated comments into the homepage, have a Tag Cloud and Latest Comments component on the sidebar and will have used Assetic to manage the asset files. You will also have seen symblog running in the production environment.

## The Homepage - Blogs and Comments
So far the homepage lists the latest blog entries but it doesn’t give any information regarding the comments for those blogs. Now that we have the `Comment` entity built we can revisit the homepage to provide this information. As we have set up the link between `Blog` and `Comment` entities we know Doctrine 2 will be able to retrieve the comments for a blog (remember we added a `$comments` member to the `Blog` entity). Let’s update the homepage view template located at `src/Blogger/BlogBundle/Resources/views/Page/index.html.twig` with the following.

```twig
{# src/Blogger/BlogBundle/Resources/views/Page/index.html.twig #}

{# .. #}

<footer class="meta">
    <p>Comments: {{ blog.comments|length }}</p>
    <p>Posted by <span class="highlight">{{ blog.author }}</span> at {{ blog.created|date('h:iA') }}</p>
    <p>Tags: <span class="highlight">{{ blog.tags }}</span></p>
</footer>

{# .. #}
```

We have used the `comments` getter to retrieve the blog comments and then passed the collection through the Twig length filter. If you have a look at the homepage now via `http://symblog.dev/app_dev.php/` or `http://localhost:8000` you will see the number of comments for each blog being displayed.

As explained above, we already informed Doctrine 2 that the `$comments` member of the `Blog` entity is mapped to the `Comment` entity. We achieved this in the previous chapter with the following metadata in the `Blog` entity located at `src/Blogger/BlogBundle/Entity/Blog.php`.

```php
// src/Blogger/BlogBundle/Entity/Blog.php

/**
 * @ORM\OneToMany(targetEntity="Comment", mappedBy="blog")
 */
protected $comments;
```

So we know Doctrine 2 is aware of the relationship between blogs and comments, but how did it populate the `$comments` member with the related Comment entities? If you remember back to the `BlogRepository` method we created (shown below) to get the homepage blogs we made no selection to retrieve the related `Comment` entities.

```php
// src/Blogger/BlogBundle/Repository/BlogRepository.php

public function getLatestBlogs($limit = null)
{
    $qb = $this->createQueryBuilder('b')
               ->select('b')
               ->addOrderBy('b.created', 'DESC');

    if (false === is_null($limit))
        $qb->setMaxResults($limit);

    return $qb->getQuery()
              ->getResult();
}
```

However, Doctrine 2 uses a process called lazy loading where the `Comment` entities are retrieved from the database as and when required, in our case when the call to `{{ blog.comments|length }}` is made. We can demonstrate this process using the developer toolbar. We have already started to explore the basics of the developer toolbar and it’s now time to introduce one of its most useful features, the Doctrine 2 profiler. The Doctrine 2 profiler can be accessed by clicking the last icon in the developer toolbar. The number next to this icon shows the number of queries executed on the database for the current HTTP request.