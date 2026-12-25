---
layout: default
title: stellvick apps
summary: Personal applications by stellvick, with their privacy policies.
---
# stellvick apps

Personal applications, each with its privacy policy.

{% assign apps = site.pages | where_exp: "p", "p.app" | sort: "app" %}
{% for p in apps %}
## [{{ p.app }}]({{ p.url | relative_url }})

{{ p.summary }}
{% endfor %}
