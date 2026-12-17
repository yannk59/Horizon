---
layout: default
title: "Horizon Summary: 2026-12-17 (FR)"
date: 2026-12-17
lang: fr
---

> From 58 items, 2 important content pieces were selected

---

**Startups &amp; innovation**
1. [Criteo ferait l&\#x27;objet d&\#x27;un rachat d&\#x27;environ 1,5 milliard de dollars](#item-startup-news-1) ⭐️ 7.0/10

**Technology News**
1. [Escalade de privilèges du noyau Linux depuis la v4.20 \(DirtyWrap\)](#item-tech-news-1) ⭐️ 8.0/10

---

## Startups &amp; innovation

<a id="item-startup-news-1"></a>
### [Criteo ferait l&\#x27;objet d&\#x27;un rachat d&\#x27;environ 1,5 milliard de dollars](https://www.maddyness.com/2026/12/16/lex-fleuron-de-la-french-tech-criteo-va-se-faire-racheter-pour-15-milliard-de-dollars/) ⭐️ 7.0/10

Maddyness annonce que Criteo, ancien fleuron de la French Tech, va être racheté pour environ 1,5 milliard de dollars. Le contenu de l&\#x27;article indique par ailleurs que Criteo fait l&\#x27;objet d&\#x27;une offre de rachat de 1,27 milliard d&\#x27;euros de la part d&\#x27;AppLovin, sans que les deux montants soient rapprochés dans la source. Le texte ne précise ni la structure de l&\#x27;opération, ni les conditions de réalisation, ni une confirmation par les parties.

rss · Maddyness · Dec 16, 18:46

**「Contexte de l&\#x27;offre」** Criteo est un acteur français de la publicité en ligne, dont les dépêches consultées décrivent l&\#x27;opération comme une offre d&\#x27;AppLovin. Selon ces sources, AppLovin a soumis une offre contraignante de 27,50 dollars par action en numéraire, dans le cadre d&\#x27;un accord d&\#x27;option conclu avec Criteo. Reuters évoque une valeur d&\#x27;environ 1,2 milliard de dollars, hors trésorerie et titres détenus par Criteo au 30 septembre, un chiffre qui diffère des 1,5 milliard de dollars du titre.

**「À retenir」** Si l&\#x27;opération se confirme, elle constitue une sortie de grande ampleur pour une entreprise française de l&\#x27;adtech fondée à Paris, ce qui peut nourrir la confiance des investisseurs dans les exits des licornes françaises. Les fondateurs et les responsables de programmes devraient toutefois attendre la confirmation officielle de l&\#x27;acquéreur et du montant final avant d&\#x27;en tirer des conclusions.

<details><summary>References</summary>
<ul>
<li>CRITEO fait l’objet d’une offre de rachat de 1,27 milliard d’euros par APPLOVIN — FrenchWeb</li>
<li>AppLovin offers about $1.5 billion for French adtech firm Criteo | Reuters</li>
<li>AppLovin Submits Binding Offer to Acquire Criteo for $27.50 Per Share in Cash to Accelerate Growth of Consumer Advertising Business</li>

</ul>
</details>

**Tags**: `#Criteo`, `#M&amp;A`, `#French Tech exits`, `#adtech`, `#France startups`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Escalade de privilèges du noyau Linux depuis la v4.20 \(DirtyWrap\)](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 8.0/10

Un message sur oss-sec décrit une faille d&\#x27;escalade de privilèges locale \(LPE\) dans le noyau Linux, présentée comme touchant les versions depuis la v4.20, et renvoie à une page nommée « DirtyWrap ». Selon un commentaire de la discussion, un proof of concept fonctionne tel quel et aucune version corrigée du noyau n&\#x27;était encore publiée au moment de la discussion. L&\#x27;auteur affirme aussi avoir utilisé la faille pour sortir d&\#x27;un conteneur Docker par défaut vers root sur l&\#x27;hôte, sous Ubuntu 22.04 et 24.04 ; cette affirmation n&\#x27;est pas vérifiée à partir des éléments fournis.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**「Contexte」** kTLS est le module TLS du noyau Linux, et l&\#x27;exploit « DirtyWrap » passe par la création d&\#x27;un socket kTLS configuré avec l&\#x27;option TLS\_TX pour préparer l&\#x27;état vulnérable du noyau. Le cache de pages \(page cache\) du noyau conserve en mémoire le contenu des fichiers ; selon le message oss-sec, la faille CVE-2026-145930 permettrait d&\#x27;écraser ce cache pour un fichier que l&\#x27;utilisateur peut seulement lire.

**「Conséquence pour les administrateurs」** Les systèmes exécutant des noyaux concernés restent exposés tant qu&\#x27;aucun correctif n&\#x27;est publié, et un commentateur indique que blacklister le module tls ne suffit pas, car bonding charge tls comme dépendance. Ce point reste une affirmation de commentateur, à vérifier avant de l&\#x27;utiliser comme mesure d&\#x27;atténuation.

**「Points soulevés dans la discussion」** Un commentateur juge la faille sérieuse et affirme que le PoC fonctionne directement, tandis qu&\#x27;un autre explique que la dépendance à kTLS est déterminante, car bonding ne charge tls que si kTLS est compilé. Un autre utilisateur note qu&\#x27;Android n&\#x27;active généralement pas kTLS, et un commentateur demande comment une évasion de conteneur est techniquement possible.

<details><summary>References</summary>
<ul>
<li><a href="https://sploitus.com/exploit?id=E663F4E1-0BE8-5171-8B15-F4CA33926190">DirtyWrap kTLS -based local privilege escalation exploit... | Sploitus</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec: CVE-2026-145930 &quot; Dirty Wrap &quot;: Linux privilege escalation ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel security`, `#privilege escalation`, `#kTLS`, `#container escape`, `#vulnerability disclosure`

---