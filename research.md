---
layout: page
permalink: /research/
title: Research
---

Jump to [Publications](#peer-reviewed-publications), [Thesis](#doctoral-thesis), [Talks](#invited-talks), [Media](#media-coverage), [Reviewing](#professional-service)

---

## Publications

{% assign thumbnail="right" %}

{% for pub in site.data.cv.publications %}
<!-- {% if pub.image %}
{% include image.html url=pub.image caption="" height="80px" align=thumbnail %}
{% endif %} -->
{{pub.author}}<br />
**{{pub.title}}**<br />
*{{pub.journal}}*
{% if pub.note %} *({{pub.note}})*
{% endif %} *{{pub.year}}* {% if pub.doi %}[[doi]({{pub.doi}})]{% endif %} {% if pub.github %}[[github]({{pub.github}})]{% endif %} {% if pub.huggingface %}[[huggingface]({{pub.huggingface}})]{% endif %} {% if pub.hfmodel %}[[hf model]({{pub.hfmodel}})]{% endif %} {% if pub.hfdataset %}[[hf dataset]({{pub.hfdataset}})]{% endif %} {% if pub.url %}[[web]({% if pub.internal %}{{pub.url | prepend: site.baseurl}}{% else %}{{pub.url}}{% endif %})]{% endif %}{% if pub.media %}<br />Media:{% for article in pub.media %} [[{{article.name}}]({{article.url}})]{% endfor %}{% endif %}

{% endfor %}

-----

## Invited talks

{% for talk in site.data.cv.talks %}
- {{talk.date}}: {{talk.venue}} [[url]({{talk.url}})]{% if talk.slides %}
[[slides]({{talk.slides}})]{% endif %}

{% endfor %}


-----

## Doctoral thesis

**Algorithms & perceptual analysis for interactive free viewpoint image-based navigation** [[web]({{ "/research/thesis/" | prepend: site.baseurl}})]<br />
*Adviser: [George Drettakis](http://www-sop.inria.fr/members/George.Drettakis)* <br />
[INRIA](http://www.inria.fr/sophia), 2014

------

## Professional service

- Grant proposals{% for review in site.data.cv.reviews.grants %}
    - {{review.title}} {% for y in review.years %} [{% if review.url %}[{{y.year}}]({{review.url}}){% else %}{{y.year}}{% endif %}] {% endfor %}<br />{% endfor %}

- Conference reviews{% for review in site.data.cv.reviews.conference %}
    - {{review.title}} {% for y in review.years %} [{% if y.url %}[{{y.year}}]({{y.url}}){% else %}{{y.year}}{% endif %}] {% endfor %}<br />{% endfor %}

- Journal reviews{% for review in site.data.cv.reviews.journal %}
    - {{review.title}} {% for y in review.years %} [{% if review.url %}[{{y.year}}]({{review.url}}){% else %}{{y.year}}{% endif %}] {% endfor %}<br />{% endfor %}
