{% assign pp = page.paper %}**Yongjun Zhang** ({{ pp.date | slice: 0, 4 }}). *{{ pp.journal | default: pp.publisher }}*. DOI: [{{ pp.doi }}](https://doi.org/{{ pp.doi }}){% if pp.pdf %} · [PDF]({{ pp.pdf }}){% endif %}{% if pp.preprint %} · [Preprint]({{ pp.preprint }}){% endif %}

**{{ pp.abstract_label | default: "Abstract" }}.** {{ pp.abstract }}

**Cite as:** Zhang, Yongjun. {{ pp.date | slice: 0, 4 }}. "{{ pp.title }}." *{{ pp.journal | default: pp.publisher }}*. https://doi.org/{{ pp.doi }}
