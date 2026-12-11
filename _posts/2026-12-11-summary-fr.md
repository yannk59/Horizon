---
layout: default
title: "Horizon Summary: 2026-12-11 (FR)"
date: 2026-12-11
lang: fr
---

> From 47 items, 1 important content pieces were selected

---

**Technology News**
1. [orjson : vulnérabilités critiques non corrigées dans la bibliothèque JSON Python](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [orjson : vulnérabilités critiques non corrigées dans la bibliothèque JSON Python](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits affirme avoir découvert des vulnérabilités critiques dans orjson, une bibliothèque Python/C d&\#x27;analyse JSON, sans avoir pu obtenir de son mainteneur une version corrigée. Selon Trail of Bits, les utilisateurs qui traitent du JSON provenant de sources non fiables devraient agir immédiatement : supprimer orjson ou passer au fork meteorjson, que Trail of Bits a publié. La source ne donne ni identifiant CVE, ni versions concernées, ni détails d&\#x27;exploitation, et ces informations ne peuvent donc pas être vérifiées à partir de cet article. D&\#x27;après gitranks, un service tiers, orjson serait le 155e paquet le plus populaire sur PyPI, avec 227 millions de téléchargements mensuels, et ses dépendants incluent vLLM, AutoGPT, Streamlit et DSPy.

rss · Simon Willison · Dec 11, 08:30

**「Contexte」** orjson est une bibliothèque Python de parsing JSON écrite en C. Selon Trail of Bits, les failles non corrigées peuvent permettre l&\#x27;exécution de code et l&\#x27;empoisonnement de cache JSON. meteorjson, fork drop-in d&\#x27;orjson publié par Trail of Bits, conserve la stabilité de l&\#x27;API d&\#x27;orjson 3.13.0 et bénéficie d&\#x27;une fenêtre de maintenance de six mois, qui s&\#x27;achève le 31 mai 2027.

**「Impact et action」** Les équipes qui utilisent orjson directement, ou indirectement via une dépendance, sont concernées, car la source recommande de vérifier que aucun des logiciels ou bibliothèques utilisés ne dépend d&\#x27;orjson. Il est donc utile d&\#x27;inspecter l&\#x27;arbre complet des dépendances des projets exposés à des entrées JSON externes.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://github.com/trailofbits/meteorjson">GitHub - trailofbits/ meteorjson : Efficient JSON parsing library · GitHub</a></li>

</ul>
</details>

**Tags**: `#security vulnerabilities`, `#orjson`, `#Python`, `#open source supply chain`, `#JSON parsing`

---