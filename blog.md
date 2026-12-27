---
layout: default
title: 📝 blog
---
<h1>Posts</h1>

{% assign categories = site.categories | sort %}
{% assign visible_posts = site.posts | where_exp: "post", "post.hidden != true" %}
{% if visible_posts.size > 0 %}
  <div class="blog-tabs">
    <div class="blog-tab-list" role="tablist" aria-label="Post categories">
      {% assign visible_category_count = 0 %}
      {% for category in categories %}
        {% assign category_name = category[0] %}
        {% assign category_posts = category[1] | where_exp: "post", "post.hidden != true" %}
        {% if category_posts.size > 0 %}
          {% assign visible_category_count = visible_category_count | plus: 1 %}
          <button
            id="{{ category_name | slugify }}-tab"
            class="blog-tab"
            type="button"
            role="tab"
            aria-controls="{{ category_name | slugify }}-panel"
            aria-selected="{% if visible_category_count == 1 %}true{% else %}false{% endif %}">
            {{ category_name | capitalize }}
          </button>
        {% endif %}
      {% endfor %}
    </div>

    <div>
      {% assign visible_category_count = 0 %}
      {% for category in categories %}
        {% assign category_name = category[0] %}
        {% assign category_posts = category[1] | where_exp: "post", "post.hidden != true" %}
        {% if category_posts.size > 0 %}
          {% assign visible_category_count = visible_category_count | plus: 1 %}
          <section
            id="{{ category_name | slugify }}-panel"
            class="blog-tab-panel"
            role="tabpanel"
            aria-labelledby="{{ category_name | slugify }}-tab"
            {% unless visible_category_count == 1 %}hidden{% endunless %}>
            <ul class="category-posts">
              {% for post in category_posts %}
                <li>
                  <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
                  <p class="date">{{ post.date | date: "%B %-d, %Y" }}</p>
                  {{ post.excerpt }}
                </li>
              {% endfor %}
            </ul>
          </section>
        {% endif %}
      {% endfor %}
    </div>
  </div>
{% else %}
  <p>No visible posts have been published yet.</p>
{% endif %}

<script>
  document.querySelectorAll('.blog-tab').forEach(function (tab) {
    tab.addEventListener('click', function () {
      document.querySelectorAll('.blog-tab').forEach(function (item) {
        item.setAttribute('aria-selected', item === tab);
      });

      document.querySelectorAll('.blog-tab-panel').forEach(function (panel) {
        panel.hidden = panel.id !== tab.getAttribute('aria-controls');
      });
    });
  });
</script>