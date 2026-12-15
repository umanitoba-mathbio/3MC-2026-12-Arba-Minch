---
layout: default
---

## 3MC-PIMS-SIMONS Summer School on Mathematical Modelling and Emerging Tools

**14–24 December 2026 · Arba Minch University, Arba Minch, Ethiopia**

This site hosts course material for the [3MC-PIMS-SIMONS Summer School 2026](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026). For the full schedule, course descriptions and logistics, please refer to the official [Programme](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026/Program) and [Mini-Courses](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026/Mini-Courses) pages.

All files are also accessible directly in the [GitHub repository](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch), where you can browse folders, clone the repository or download an archive using the links in the sidebar.

---

## Mini-Courses

### Mini-course 1: Prof Stephanie Portet

**Mathematical Modelling as an Investigation Tool**

- [Material page](stephanie-portet/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/stephanie-portet)
- [Lecture 1: Introduction to Mathematical Modelling — Workflow and Basic Concepts](stephanie-portet/Portet_2026_1.pdf)
- [Lecture 2: Writing a Model](stephanie-portet/Portet_2026_2.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/stephanie-portet/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'Portet_2026_1.pdf' or file.name == 'Portet_2026_2.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 2: Prof Sophie Dabo

**Introduction to Statistical and Machine Learning**

- [Material page](sophie-dabo/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/sophie-dabo)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/sophie-dabo/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 3: Prof Julien Arino

**Mathematical Modelling in Days of LLMs and genAI**

- [Course web page](https://julien-arino.github.io/2026-Arba-Minch-course/) · [GitHub repository](https://github.com/julien-arino/2026-Arba-Minch-course)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/julien-arino/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 4: Prof James Watmough

**Introduction to Mathematical Epidemiology and Immunology**

- [Material page](james-watmough/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/james-watmough)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/james-watmough/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 5: Prof Mohammed Yiha Dawed

**Introduction to Mathematical Ecology and Analysis**

- [Material page](mohammed-yiha-dawed/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/mohammed-yiha-dawed)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/mohammed-yiha-dawed/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 6: Prof Legesse Lemecha Obsu

**An Introduction to Optimal Control Theory and Its Applications in Public Health and Ecology**

- [Material page](legesse-lemecha-obsu/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/legesse-lemecha-obsu)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/legesse-lemecha-obsu/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 7: Prof Patrick Tchepmo Djomegni

**Structured Models in Biology**

- [Material page](patrick-tchepmo-djomegni/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/patrick-tchepmo-djomegni)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/patrick-tchepmo-djomegni/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

### Mini-course 8: Prof Mohammed Abebe

**Introduction to Python for Machine Learning**

- [Material page](mohammed-abebe/) · [GitHub folder](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/tree/main/mohammed-abebe)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/mohammed-abebe/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

## Projects

1. [Mathematical modeling and machine learning for predicting and controlling of antimicrobial resistant food born bacteria along the dairy value chain in Ethiopia](projects/amr-dairy-value-chain-ethiopia.html)
2. [Mathematical modelling of climate and human mobility effects on spatial malaria transmission in Ethiopia](projects/malaria-climate-mobility-ethiopia.html)
3. [Integrated dynamical modeling, machine learning, and optimal control frameworks for eradicating enset bacterial wilt (*Xanthomonas vasicola* pv. *musacearum*) in Southern Ethiopia](projects/enset-bacterial-wilt-ethiopia.html)
4. [Data-driven dynamical modeling, machine learning, and model predictive control for phytosanitary protection of mango (*Mangifera indica*) orchards in Ethiopia](projects/mango-disease-modeling-ethiopia.html)
5. [Mathematical modeling, machine learning, and optimal control frameworks for mitigating soil acidity impacts on barley (*Hordeum vulgare* L.) production in Ethiopia](projects/soil-acidity-barley-ethiopia.html)
6. [Modelling optimal configurations of interventions for cost-effective malaria elimination in Cameroon](projects/malaria-elimination-cameroon.html)
