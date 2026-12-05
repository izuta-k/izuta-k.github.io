---
layout: default
permalink: /
---
<h1>Welcome to my blog</h1>
<p>This blog is a personal project for tracking and sharing my research alongside personal and casual posts. So that I can keep myself on track when I have a lot of free time.</p>

<p> Lately I have started a lot of technical projects and I wanted to turn the blog format into a more flexible form. Thats why the style is kinda bland right now. I am no graphics designer after all. In a couple of weeks I hope that I will put the blog into its rails for my new purposes. </p>


<div class="home-grid">
    
    <div class="home-grid">
    <h3> Latest Project </h3>
    {% for post in site.research %}
        <div class="home-cards">
        <h4><a href="{{ post.url | relative.url}}"></a></h4>
        <p>{{ post.excerpt | strip_html | truncatewords: 30}}</p>
        </div>
    {% endfor %}
    </div>

    <div class="home-grid">
    <h3>Latest Writings</h3>
    {% for post in site.posts limit:4 %}
        <div class="home-cards">
        <h5><a href="{{ post.url | relative_url}}">{{ post.title}}</a></h5>
        <p>{{ post.excerpt | strip_html | truncatewords: 18}}</p>
        </div>
    {% endfor %}
    </div>
</div>