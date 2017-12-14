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
