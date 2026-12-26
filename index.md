---
layout: default
---

## 3MC-PIMS-SIMONS Summer School on Mathematical Modelling and Emerging Tools

**14–24 December 2026 · Arba Minch University, Arba Minch, Ethiopia**

This site hosts course material for the [3MC-PIMS-SIMONS Summer School 2026](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026). For the full schedule, course descriptions and logistics, please refer to the official [Programme](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026/Program) and [Mini-Courses](https://natural-sciences.nwu.ac.za/paa/3MC-PIMS-SIMONS-Summer-School-2026/Mini-Courses) pages.

All files are also accessible directly in the [GitHub repository](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch), where you can browse folders, clone the repository or download an archive using the links in the sidebar.

<div class="tab-bar" role="tablist" aria-label="Main sections">
  <button id="tab-courses" class="tab-button active" role="tab" aria-selected="true" aria-controls="panel-courses" data-tab="courses" type="button">Course Material</button>
  <button id="tab-projects" class="tab-button" role="tab" aria-selected="false" aria-controls="panel-projects" data-tab="projects" type="button">Projects</button>
</div>

<div id="panel-courses" class="tab-panel active" role="tabpanel" aria-labelledby="tab-courses" markdown="1">

**Stéphanie Portet**  
[Mathematical Modelling as an Investigation Tool](stephanie-portet/)

- [Lecture 1: Introduction to Mathematical Modelling — Workflow and Basic Concepts](stephanie-portet/stephanie-lecture01-intro-modelling.pdf)
- [Lecture 2: Writing a Model](stephanie-portet/stephanie-lecture02-writing-a-model.pdf)
- [Lecture 3: Mathematical Analysis of ODE Models](stephanie-portet/stephanie-lecture03-ode-analysis.pdf)
- [Lecture 4: Model Calibration and Selection](stephanie-portet/stephanie-lecture04-model-calibration-selection.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/stephanie-portet/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'stephanie-lecture01-intro-modelling.pdf' or file.name == 'stephanie-lecture02-writing-a-model.pdf' or file.name == 'stephanie-lecture03-ode-analysis.pdf' or file.name == 'stephanie-lecture04-model-calibration-selection.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Sophie Dabo**  
[Introduction to Statistical and Machine Learning](sophie-dabo/)

- [Lecture 1: From Statistical Modelling to Learning](sophie-dabo/sophie-lecture01-statistical-modelling-to-learning.pdf) ([Jupyter notebook](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/blob/main/sophie-dabo/sophie-lecture01-statistical-modelling-to-learning.ipynb) · [dataset `birthwt.csv`](sophie-dabo/birthwt.csv))
- [Lecture 2: Unsupervised Learning and Perspectives](sophie-dabo/sophie-lecture02-statistical-modelling-to-learning.pdf) ([short version](sophie-dabo/sophie-lecture02-statistical-modelling-to-learning_short.pdf) · [Jupyter notebook](https://github.com/umanitoba-mathbio/3MC-2026-12-Arba-Minch/blob/main/sophie-dabo/sophie-lecture02-statistical-modelling-to-learning.ipynb))
- [Lectures 3 and 4: Core Supervised Learning Methods](sophie-dabo/sophie-lecture03-04-statistical-modelling-to-learning.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/sophie-dabo/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'sophie-lecture01-statistical-modelling-to-learning.pdf' or file.name == 'sophie-lecture01-statistical-modelling-to-learning.ipynb' or file.name == 'birthwt.csv' or file.name == 'sophie-lecture02-statistical-modelling-to-learning.pdf' or file.name == 'sophie-lecture02-statistical-modelling-to-learning_short.pdf' or file.name == 'sophie-lecture02-statistical-modelling-to-learning.ipynb' or file.name == 'sophie-lecture03-04-statistical-modelling-to-learning.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Julien Arino**  
[Mathematical Modelling in Days of LLMs and genAI](julien-arino/)

- [Course web page](https://julien-arino.github.io/2026-Arba-Minch-course/) · [GitHub repository](https://github.com/julien-arino/2026-Arba-Minch-course)
- [Lecture 1: Neural networks, LLMs and genAI: a brief theoretical overview](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/L01-NN-LLM-theory.pdf)
- [Lecture 2: Neural networks, LLMs and genAI: computational aspects](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/L02-NN-LLM-computation.pdf)
- [Lecture 3: Some case studies](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/L03-case-studies.pdf)
- [Lecture 4: A few last remarks about modelling](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/L04-compartments-sojourn-times.pdf)
- [Lecture L∞: Do's and don'ts of using genAI in research](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/Linf-dos-and-donts.pdf)
- [Course bibliography](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/course-bibliography.pdf) ([BibTeX](https://julien-arino.github.io/2026-Arba-Minch-course/SLIDES/course-bibliography.bib))
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/julien-arino/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**James Watmough**  
[Introduction to Mathematical Epidemiology and Immunology](james-watmough/)

- [Lectures 1 and 2: A Stochastic Introduction to Mathematical Epidemiology I](james-watmough/james-lecture01-02-stochastic-intro-math-epidemiology.pdf)
- [Lecture 3: Introduction to Mathematical Epidemiology II](james-watmough/james-lecture03-intro-math-epidemiology-2.pdf)
- [Lecture 4: Introduction to Mathematical Immunology](james-watmough/james-lecture04-intro-math-immunology.pdf)
- [James Watmough's teaching page](https://jameswatmough.github.io/teaching/)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/james-watmough/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'james-lecture01-02-stochastic-intro-math-epidemiology.pdf' or file.name == 'james-lecture03-intro-math-epidemiology-2.pdf' or file.name == 'james-lecture04-intro-math-immunology.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Mohammed Yiha Dawed**  
[Introduction to Mathematical Ecology and Analysis](mohammed-yiha-dawed/)

- [Lectures](mohammed-yiha-dawed/mohammed-yiha-lectures-intro-math-ecology.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/mohammed-yiha-dawed/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'mohammed-yiha-lectures-intro-math-ecology.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Legesse Lemecha Obsu**  
[An Introduction to Optimal Control Theory and Its Applications in Public Health and Ecology](legesse-lemecha-obsu/)

- [Lecture 1: Foundations of Optimal Control Theory and Basic Concepts](legesse-lemecha-obsu/legesse-lecture01-optimal-control-foundations.pdf)
- [Lecture 2: Computational Method and Applications in Public Health and Ecology](legesse-lemecha-obsu/legesse-lecture02-computational-method-applications.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/legesse-lemecha-obsu/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'legesse-lecture01-optimal-control-foundations.pdf' or file.name == 'legesse-lecture02-computational-method-applications.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Patrick Tchepmo Djomegni**  
[Structured Models in Biology](patrick-tchepmo-djomegni/)

- [Lecture 1: Introduction, motivating applications, derivation of McKendrick–von Foerster equation](patrick-tchepmo-djomegni/patrick-lecture01-mckendrick-von-foerster.pdf)
- [Lecture 2: Transport equation on R and R+, Renewal problem](patrick-tchepmo-djomegni/patrick-lecture02-transport-equation-renewal.pdf)
- [Examples of structured population models in biology: from structured population dynamics to fragmentation and coagulation](patrick-tchepmo-djomegni/florence-structured-population-models.pdf) (by Florence Hubert)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/patrick-tchepmo-djomegni/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'patrick-lecture01-mckendrick-von-foerster.pdf' or file.name == 'patrick-lecture02-transport-equation-renewal.pdf' or file.name == 'florence-structured-population-models.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

---

**Mohammed Abebe**  
[Introduction to Python for Machine Learning](mohammed-abebe/)

- [Lectures 1–3](mohammed-abebe/mohammed-abebe-lectures-python-ml.pdf)
{% capture course_list %}{% for file in site.static_files %}{% if file.path contains '/mohammed-abebe/' and file.extname != '.md' %}{% unless file.path contains '/FIGS/' or file.path contains '/figs/' or file.name == 'mohammed-abebe-lectures-python-ml.pdf' %}  <li><a href="{{ file.path | relative_url }}">{{ file.name }}</a></li>
{% endunless %}{% endif %}{% endfor %}{% endcapture %}{% assign course_list = course_list | strip %}{% if course_list != "" %}

<ul>
{{ course_list }}
</ul>
{% endif %}

</div>

<div id="panel-projects" class="tab-panel" role="tabpanel" aria-labelledby="tab-projects" markdown="1">

1. [Mathematical modeling and machine learning for predicting and controlling of antimicrobial resistant food born bacteria along the dairy value chain in Ethiopia](projects/amr-dairy-value-chain-ethiopia.html)
2. [Mathematical modelling of climate and human mobility effects on spatial malaria transmission in Ethiopia](projects/malaria-climate-mobility-ethiopia.html)
3. [Integrated dynamical modeling, machine learning, and optimal control frameworks for eradicating enset bacterial wilt (*Xanthomonas vasicola* pv. *musacearum*) in Southern Ethiopia](projects/enset-bacterial-wilt-ethiopia.html)
4. [Data-driven dynamical modeling, machine learning, and model predictive control for phytosanitary protection of mango (*Mangifera indica*) orchards in Ethiopia](projects/mango-disease-modeling-ethiopia.html)
5. [Mathematical modeling, machine learning, and optimal control frameworks for mitigating soil acidity impacts on barley (*Hordeum vulgare* L.) production in Ethiopia](projects/soil-acidity-barley-ethiopia.html)
6. [Modelling optimal configurations of interventions for cost-effective malaria elimination in Cameroon](projects/malaria-elimination-cameroon.html)

</div>

<script>
(function () {
  var buttons = document.querySelectorAll('.tab-button');
  var panels = {
    courses: document.getElementById('panel-courses'),
    projects: document.getElementById('panel-projects')
  };

  function activateTab(name, updateHash) {
    if (!panels[name]) name = 'courses';
    buttons.forEach(function (btn) {
      var isActive = btn.getAttribute('data-tab') === name;
      btn.classList.toggle('active', isActive);
      btn.setAttribute('aria-selected', isActive ? 'true' : 'false');
    });
    Object.keys(panels).forEach(function (key) {
      panels[key].classList.toggle('active', key === name);
    });
    if (updateHash && window.history && window.history.replaceState) {
      var hash = name === 'courses' ? window.location.pathname : '#' + name;
      window.history.replaceState(null, '', hash);
    }
  }

  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      activateTab(btn.getAttribute('data-tab'), true);
    });
  });

  function syncFromHash() {
    var hash = window.location.hash.replace('#', '');
    activateTab(hash === 'projects' ? 'projects' : 'courses', false);
  }

  window.addEventListener('hashchange', syncFromHash);
  syncFromHash();
})();
</script>
