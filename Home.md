# Optimisez un site web existant

***

## Introduction

Ce wiki est crée dans le cadre du projet de la formation de **Développeur Web d'OpenClassroom**. Le but de ce projet est de rendre plus performant et d'améliorer le référencement du site **La chouette agence**.

les points sur lesquels travailler : 

* **Analyse de l’état actuel de SEO du site fourni**
* **10 recommandations pour améliorer le SEO du site**
* **Amélioration du SEO du site**
* **Accessibilité du site web**
* **Comparaison des résultats**

***
## **1. Analyse de l’état actuel de SEO du site fourni**
[Audit realisé avec Measure](https://lighthouse-dot-webdotdevsite.appspot.com//lh/html?url=https%3A%2F%2Fbastien-oc20.github.io%2Focr-projet4%2Fpages%2Farchive%2Findex.html)

### Performance : 86%
* Les images sont trop volumineuses 
* leurs formats n'est pas adaptés pour le web 
* leurs dimensions sont trop grandes
* Les ressources du rendu des blocs sont trop volumineuses
* Les fichiers JavaScript sont trop lourdes et obsolètes 
* Pas de Cache-control 

### Accessibilité : 84%
* Contraste pas assez élevé (Contrast Ratio:2.22:1)
* Heading level mal employé 
* La langue du site n'est pas clairement indiquée lang="defaut" 
* Absence de texte alternatif "alt" pour les liens  

### Best practise : 85%
* Les librairies Jquery et bootstrap obsolétes
* Emploi d'image au lieu d'un text 

### SEO : 78%
* Absence des balises <meta> pour décrire le site
* Keyword mal définit
* Emploi d'attribut style dans les balises HTML
* Balise <div> trop recurrentes
* Trop de liens externes inappropriés 
* Absence du fichier robots.txt
* Absence du fichier sitemap.xml
* Absence de la balise canonical
* Absence du fichier pour contrôler le cache .htaccess
* Rendu mobile-first non optimisé

