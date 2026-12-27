---
# 내용은 _data/projects.yml 에서 고칩니다
icon: fas fa-folder-open
order: 5
description: 권민찬이 만들고 검증한 백엔드, 인프라, 보안 프로젝트
---

직접 만들고, 실제로 돌려 확인한 프로젝트입니다. 이름을 누르면 과정과 트러블슈팅을 적은 글로 이동합니다.
{: .tv-page-lead }

{% for p in site.data.projects.featured %}
<section class="tv-project" markdown="0">
  <!-- 테마가 이미지 링크를 다시 쓰므로 a와 img는 한 줄에 붙여 둡니다 -->
  <div class="tv-project-cover"><a href="{{ p.url | relative_url }}" tabindex="-1" aria-hidden="true"><img src="{{ '/assets/img/covers/' | append: p.cover | append: '.webp' | relative_url }}" width="1200" height="630" alt="{{ p.alt }}"></a></div>
  <div class="tv-project-body">
    <h2 id="{{ p.cover }}"><a href="{{ p.url | relative_url }}">{{ p.name }}</a></h2>
    <p>{{ p.summary }}</p>
    <ul>
      {% for r in p.results %}<li>{{ r }}</li>{% endfor %}
    </ul>
    <dl>
      <div><dt>기간</dt><dd>{{ p.period }}</dd></div>
      <div><dt>팀</dt><dd>{{ p.team }}</dd></div>
      <div><dt>맡은 일</dt><dd>{{ p.role }}</dd></div>
      <div><dt>기술</dt><dd>{{ p.tech }}</dd></div>
    </dl>
    <p class="tv-links">
      {% for l in p.links %}<a href="{% if l.url contains '://' %}{{ l.url }}{% else %}{{ l.url | relative_url }}{% endif %}">{{ l.label }}</a>{% endfor %}
      {% if p.note %}<span>{{ p.note }}</span>{% endif %}
    </p>
  </div>
</section>
{% endfor %}

<h2 id="team-services">팀으로 만든 서비스</h2>

<div class="tv-services" markdown="0">
{% for p in site.data.projects.team %}
  <article>
    <h3><a href="{{ p.url | relative_url }}">{{ p.name }}</a></h3>
    <p class="tv-service-summary">{{ p.summary }}</p>
    <p>{{ p.result }}</p>
    <p class="tv-meta">{{ p.period }}<br>{{ p.team }}<br>{{ p.tech }}</p>
    <p class="tv-links"><a href="{{ p.repo }}">GitHub</a></p>
  </article>
{% endfor %}
</div>

<h2 id="others">그 밖의 프로젝트</h2>

<dl class="tv-others" markdown="0">
{% for p in site.data.projects.others %}
  <dt>{{ p.name }}</dt>
  <dd>{{ p.detail }}</dd>
{% endfor %}
</dl>
