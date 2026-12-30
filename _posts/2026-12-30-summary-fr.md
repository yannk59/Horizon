---
layout: default
title: "Horizon Summary: 2026-12-30 (FR)"
date: 2026-12-30
lang: fr
---

> From 42 items, 2 important content pieces were selected

---

**Technology News**
1. [Faille glibc vieille de 26 ans, signalée comme accès root local sans mot de passe](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP : corruption de mémoire noyau Linux à distance dans la configuration par défaut](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Faille glibc vieille de 26 ans, signalée comme accès root local sans mot de passe](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Un article de recherche publié sur Hacker News le 29 décembre 2026 décrit une faille de glibc, la bibliothèque C standard de la plupart des systèmes Linux, qui permettrait à un utilisateur local d&\#x27;obtenir les droits root sans mot de passe. Selon le titre, la faille existerait depuis 26 ans, mais le contenu complet de l&\#x27;article n&\#x27;était pas disponible, de sorte que les versions touchées, les conditions d&\#x27;exploitation et l&\#x27;état du correctif ne peuvent pas être confirmés. Les commentaires évoquent un filtrage incomplet des variables d&\#x27;environnement privilégiées \(la variable OUTPUT\_CHARSET serait absente de la liste\) et une gestion du jeu de caractères acceptant des options inconnues, mais il s&\#x27;agit d&\#x27;interprétations de lecteurs, non de résultats vérifiés.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Contexte technique」** La glibc est la bibliothèque C standard de la plupart des systèmes Linux, et son mécanisme de traduction des messages d&\#x27;erreur dépend de variables d&\#x27;environnement comme LANGUAGE et OUTPUT\_CHARSET. Selon la page de Wakefield, les chercheurs ont testé ces variables sur Debian 12 en lançant su avec des arguments invalides, ce qui a fait déborder le message d&\#x27;erreur traduit sur des octets contrôlés par l&\#x27;attaquant. Une seconde page décrit alors que getopt transmettait cette chaîne traduite comme deuxième argument de fprintf, c&\#x27;est-à-dire comme chaîne de format, ce qui peut donner une primitive d&\#x27;écriture.

**「Conséquence pour les administrateurs」** Les systèmes Linux dont des programmes setuid ou setgid utilisent une glibc vulnérable sont exposés à une élévation de privilèges locale vers root, suivie sous le CVE-2026-136270 et notée 7,8 \(élevée\) par un site tiers. Les administrateurs doivent appliquer le correctif de leur distribution, dont l&\#x27;avancement est recensé par un suivi public. Les sources divergent sur la variable visée \(LANGUAGE dans l&\#x27;avis GLIBC-SA-2026-0025, OUTPUT\_CHARSET dans le suivi et les commentaires\), ce qui impose de vérifier l&\#x27;avis de sa propre distribution.

**「Lectures des commentaires」** BoppreH soutient que ce type de faille découle d&\#x27;opérations sur les chaînes jugées inutilement complexes, citant les séparateurs NUL et le fait que l&\#x27;encodage UTF-7 transforme NUL en « +AA », ce qui modifie les longueurs calculées par strlen. WalterBright, pour sa part, souligne que la spécificateur %n dans une chaîne de format peut servir de primitive d&\#x27;écriture et que le compilateur D l&\#x27;interdit dans le code marqué @safe.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26 - year - old glibc bug gives you root without a password</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 -136270 · Wakefield</a></li>
<li><a href="https://eliteperformanceexclusive.com/blog/glibc-vulnerability-cve-2026-136270">glibc CVE - 2026 -136270 | Elite Performance Exclusive</a></li>
<li><a href="https://github.com/suominen/CVE-2026-136270">GitHub - suominen/ CVE - 2026 -136270: Tracking the glibc ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#local privilege escalation`, `#Linux security`, `#vulnerability research`, `#string handling`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP : corruption de mémoire noyau Linux à distance dans la configuration par défaut](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

Un avis publié sur la liste oss-security décrit une faille de corruption de mémoire du noyau Linux exploitable à distance dans la configuration par défaut, baptisée ConfusedTCP. Le contenu de l&\#x27;avis n&\#x27;est pas fourni dans cet élément : les détails techniques, les versions du noyau concernées et les conditions d&\#x27;exploitation ne peuvent donc pas être vérifiés ici. Un commentaire de la discussion mentionne une atténuation au niveau réseau, sous forme d&\#x27;une règle iptables qui bloque certains messages ICMP « destination unreachable », mais cette commande doit être vérifiée dans l&\#x27;avis primaire avant toute application.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Contexte technique」** Selon l&\#x27;avis publié sur oss-security, la faille provoque une corruption de mémoire du noyau à distance depuis la version 3.6 de Linux \(publiée le 30 septembre 2012\). Le mécanisme décrit consiste à suivre un pointeur jusqu&\#x27;à un compteur statistique par CPU, puis à l&\#x27;incrémenter, ce qui modifie de la mémoire noyau non prévue. Les conséquences rapportées vont du kernel panic à une possible exécution de code à distance.

**「Conséquence pour les administrateurs」** Selon l&\#x27;annonce oss-security, la faille CVE-2026-157840 permet à un attaquant distant non authentifié de déclencher une lecture hors limites d&\#x27;une valeur que le noyau utilise comme pointeur. Les administrateurs de systèmes Linux doivent donc vérifier si leur noyau est concerné et appliquer le correctif de leur distribution. La commande iptables partagée dans les commentaires est tronquée dans l&\#x27;archive et n&\#x27;a pas été validée ici, il faut donc s&\#x27;appuyer sur l&\#x27;avis primaire avant de la déployer.

**「Discussion」** Un commentateur note que la commande iptables partagée a été altérée dans l&\#x27;archive de la liste, et fournit une version corrigée qui n&\#x27;a pas été vérifiée. Un autre utilisateur s&\#x27;interroge sur le moment de la divulgation, en se demandant si ces failles sont identifiées après la publication de correctifs du noyau ou si le chercheur attend la sortie d&\#x27;au moins un correctif avant de publier.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#network security`, `#vulnerability disclosure`, `#memory corruption`, `#open source security`

---