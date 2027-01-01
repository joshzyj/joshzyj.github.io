{% comment %}CV in Markdown from _data/cv.yml. Used by /cv.md and /llms-full.txt. Dates lead with bold text so Markdown never reads "2020." as a numbered list.{% endcomment %}{% assign cv = site.data.cv %}
**Yongjun Zhang**, {{ cv.address }}. Full CV: [PDF]({{ site.url }}/files/zhang-vita.pdf) (last updated {{ cv.updated }}).

### Positions

{% for x in cv.positions %}- **{{ x.when }}** · {{ x.what }}, {{ x.where }}
{% endfor %}
### Education

{% for x in cv.education %}- **{{ x.when }}** · {{ x.what }}, {{ x.where }}{% if x.note %} ({{ x.note }}){% endif %}
{% endfor %}
### Research areas

{{ cv.areas }}

### Publications

The full list with DOIs is on the [Publications page]({{ site.url }}/publications/) ([Markdown]({{ site.url }}/publications.md), [BibTeX]({{ site.url }}/publications.bib)).

### Research infrastructure and public datasets

{% for x in cv.infrastructure %}- **{{ x.name }}**{% if x.when %} ({{ x.when }}){% endif %}. {{ x.text }}{% if x.url %} [GitHub]({{ x.url }}){% endif %}
{% endfor %}
### Selected awards

{% for x in cv.awards %}- **{{ x.when }}** · {{ x.what }}, {{ x.where }}
{% endfor %}
### Selected invited talks ({{ cv.talks_year }})

{% for x in cv.talks %}- “{{ x.what }}.” {{ x.where }}
{% endfor %}
### Teaching

{% for x in cv.teaching %}- {{ x.what }} ({{ x.where }})
{% endfor %}
