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

![Symfony3 developer toolbar](https://i.imgur.com/1jPSHX9.jpg)

If you click the Doctrine 2 icon you will be presented with information regarding the queries that were executed by Doctrine 2 on the database for the current HTTP request.

![Symfony3 profiller](https://i.imgur.com/fIOtQ1w.jpg)
As you can see in the above screen shot, there are a number of queries executed for a request to the homepage. The second query executed retrieves the blog entities from the database and is executed as a result of the `getLatestBlogs()` method on the `BlogRepository` class. Following this query you will notice a number of queries that pull comments from the database, one blog at a time. We can see this because of the `WHERE t0.blog_id = ?` in each of the queries, where the `?` is replaced by the Parameter value (the blog Id) on the following line. Each of these queries are as a result of the calls to `{{ blog.comments }}` in the homepage template. Each time this function is executed, Doctrine 2 has to lazily load the `Comment` entities that relate to the `Blog` entity.

While lazy loading is very effective at retrieving related entities from the database, it’s not always the most efficient way to perform this task. Doctrine 2 provides the ability to `join` related entities together when querying the database. This way we can pull the `Blog` and related `Comment` entities out from the database in one query. Update the `QueryBuilder` code in the `BlogRepository` located at `src/Blogger/BlogBundle/Repository/BlogRepository.php` to join on the comments.

```php
// src/Blogger/BlogBundle/Repository/BlogRepository.php

public function getLatestBlogs($limit = null)
{
    $qb = $this->createQueryBuilder('b')
               ->select('b, c')
               ->leftJoin('b.comments', 'c')
               ->addOrderBy('b.created', 'DESC');

    if (false === is_null($limit))
        $qb->setMaxResults($limit);

    return $qb->getQuery()
              ->getResult();
}
```

If you now refresh the homepage and examine the Doctrine 2 output in the developer toolbar you will notice the number of queries has dropped. You can also see the comment table has been joined to the blog table.

Lazy loading and joining related entities are both very powerful concepts but they need to be used correctly. The correct balance between the 2 needs to be found to ensure your application is running as efficiently as possible. At first it might seem great to join on every related entity so you never need to lazy load and your database query count will always remain low. However, it’s important to remember that the more information you retrieve from the database, the more processing needs to be done by Doctrine 2 to hydrate this into the entity objects. More data also means more memory is used by the server to store the entity objects.

Before moving on let’s make one minor addition to the homepage template for the number of comments we have just added. Update the homepage template located at `src/Blogger/BlogBundle/Resources/views/Page/index.html.twig` to add a link to show the blog comments.

```twig
{# src/Blogger/BlogBundle/Resources/views/Page/index.html.twig #}

{# .. #}

<footer class="meta">
    <p>Comments: <a href="{{ path('BloggerBlogBundle_blog_show', { 'id': blog.id }) }}#comments">{{ blog.comments|length }}</a></p>
    <p>Posted by <span class="highlight">{{ blog.author }}</span> at {{ blog.created|date('h:iA') }}</p>
    <p>Tags: <span class="highlight">{{ blog.tags }}</span></p>
</footer>

{# .. #}
```

## The Sidebar
Currently the sidebar of symblog is looking a bit empty. We will update this with 2 common blog components, the Tag Cloud and a list of the Latest Comments.

### Tag Cloud
The Tag Cloud shows tags for each blog emphasized in a way that displays the more common tags bolder. To achieve this we need a way to retrieve all the tags for all the blogs. Let’s create some new methods in the `BlogRepository` class to do this. Update the `BlogRepository` class located at `src/Blogger/BlogBundle/Repository/BlogRepository.php` with the following.

```php
// src/Blogger/BlogBundle/Repository/BlogRepository.php

public function getTags()
{
    $blogTags = $this->createQueryBuilder('b')
                     ->select('b.tags')
                     ->getQuery()
                     ->getResult();

    $tags = array();
    foreach ($blogTags as $blogTag)
    {
        $tags = array_merge(explode(",", $blogTag['tags']), $tags);
    }

    foreach ($tags as &$tag)
    {
        $tag = trim($tag);
    }

    return $tags;
}

public function getTagWeights($tags)
{
    $tagWeights = array();
    if (empty($tags))
        return $tagWeights;

    foreach ($tags as $tag)
    {
        $tagWeights[$tag] = (isset($tagWeights[$tag])) ? $tagWeights[$tag] + 1 : 1;
    }
    // Shuffle the tags
    uksort($tagWeights, function() {
        return rand() > rand();
    });

    $max = max($tagWeights);

    // Max of 5 weights
    $multiplier = ($max > 5) ? 5 / $max : 1;
    foreach ($tagWeights as &$tag)
    {
        $tag = ceil($tag * $multiplier);
    }

    return $tagWeights;
}
```

