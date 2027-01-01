{% comment %}Publication list in Markdown, from _data/publications.yml. Used by /publications/ and the agent files.{% endcomment %}
### Peer-reviewed journal articles

{% for p in site.data.publications.articles %}{% include pub-entry.md p=p %}
{% endfor %}
### Edited volumes and special issues

{% for p in site.data.publications.books %}{% include pub-entry.md p=p %}
{% endfor %}
### Preprints, proceedings and reviews

{% for p in site.data.publications.other %}{% include pub-entry.md p=p %}
{% endfor %}
