---
layout: default
title: "Horizon Summary: 2026-12-25 (FR)"
date: 2026-12-25
lang: fr
---

> From 20 items, 2 important content pieces were selected

---

**Technology News**
1. [Porte dérobée signalée dans anacron upstream depuis décembre 2025](#item-tech-news-1) ⭐️ 8.0/10
2. [Chaîne d&\#x27;exploitation zero-click d&\#x27;AirDrop sur iOS via un bug TLS](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Porte dérobée signalée dans anacron upstream depuis décembre 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Une porte dérobée aurait été introduite dans le paquet upstream anacron, comme le signale une annonce sur la liste oss-security publiée le 24 décembre. Selon un commentaire de la communauté, seules les versions 2.3-46 à 2.3-53 seraient concernées, ces versions étant plus récentes que celle de Debian stable \(trixie, 2.3-43\), tandis que Ubuntu 26.10 et Kali Linux les auraient également distribuées. Les détails techniques du mécanisme, l&\#x27;identité de l&\#x27;auteur et ses motivations ne sont pas vérifiés à partir des éléments fournis.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Contexte」** Anacron est un planificateur de tâches qui complète cron en exécutant des commandes périodiques sur des machines qui ne sont pas allumées en permanence. Selon des commentaires de la communauté, le paquet que Debian distribue est un fork : l&\#x27;upstream d&\#x27;origine aurait été abandonné, et Debian maintient sa propre version.

**「Impact」** Les utilisateurs de Debian testing ou sid, d&\#x27;Ubuntu 26.10 ou de Kali Linux doivent vérifier si la version installée d&\#x27;anacron figure dans la plage signalée, en attendant une confirmation officielle des distributions. Selon le même commentaire, les installations Debian stable ne seraient pas touchées.

**「Discussion communautaire」** Plusieurs commentateurs s&\#x27;interrogent sur la validation de cette modification, jugée importante pour un paquet ancien et stable, et se demandent si elle a été approuvée sans examen suffisant. D&\#x27;autres font remarquer que la cible reste floue, car la charge utile est lue depuis /tmp, et rappellent que Debian a repris la maintenance d&\#x27;un fork après l&\#x27;abandon de l&\#x27;upstream d&\#x27;origine, Fedora dépendant pour sa part de cronie.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51041924">Backdoor in upstream anacron since Dec 2025 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#backdoor`, `#anacron`, `#Linux distributions`, `#open source maintenance`

---

<a id="item-tech-news-2"></a>
### [Chaîne d&\#x27;exploitation zero-click d&\#x27;AirDrop sur iOS via un bug TLS](https://calif.io/research/airdrop) ⭐️ 8.0/10

Un article de recherche en sécurité publié sur calif.io décrit une chaîne d&\#x27;exploitation zero-click visant AirDrop sur iOS, qui part d&\#x27;un bug dans la gestion des certificats TLS. Le matériel fourni ne contient pas le corps de l&\#x27;article : les détails techniques, la portée exacte et les conditions d&\#x27;exploitation ne peuvent donc pas être vérifiés ici. Le titre indique seulement que l&\#x27;attaque ne nécessite aucune interaction de l&\#x27;utilisateur.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Contexte : le correctif CVE-2026-114015」** AirDrop permet de recevoir des fichiers d&\#x27;appareils à proximité, et le mode « contacts uniquement » est censé limiter cette réception aux personnes connues. Selon The Hacker News, la faille de certificat TLS corrigée par Apple sous l&\#x27;identifiant CVE-2026-114015 dans iOS 27.3.1 permettait à un attaquant voisin de se faire passer pour le propriétaire d&\#x27;un iPhone. Calif présente la chaîne décrite dans son article comme une exploitation de ce correctif, appliquée à iOS 27.3.

**「Point de vigilance」** Un commentaire mentionne le correctif iOS 27.3.1, mais cette information n&\#x27;est étayée par aucune source fournie. Avant de considérer un appareil comme protégé, il convient de vérifier la version corrigée dans les notes de sécurité officielles d&\#x27;Apple.

**「Discussion」** Un commentateur s&\#x27;étonne que le correctif ne fasse échouer que le certificat à l&\#x27;indice 0 et continue d&\#x27;ignorer silencieusement les certificats malformés aux indices supérieurs, ce qui reste une lecture personnelle du correctif et non une information vérifiée. Un autre se demande pourquoi les bibliothèques de lecture de PDF sur iOS donnent si souvent lieu à ce type d&\#x27;exploit, et s&\#x27;interroge sur l&\#x27;absence de sandbox plus stricte.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">iOS Certificate Flaw Could Let Nearby Attackers Force iPhones ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-click exploits`, `#AirDrop`, `#TLS certificate validation`, `#vulnerability research`

---