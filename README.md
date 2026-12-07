---
title: "Web Scraping 2 - Scraper plusieurs pages"
description: "Apprends à faire passer ton robot de page en page (crawling) pour scraper plusieurs pages web avec requests et BeautifulSoup."
show_toc: true
---

Continue ton chemin avec le web scraping en apprenant à scraper plusieurs pages !

## Objectifs

- Utiliser *BeautifulSoup* pour réaliser le *scraping* de plusieurs pages web

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Web Scraping 1 - Introduction"](https://simplonco.github.io/data-web-scraping-1-introduction/)

## Job quest, la suite

> Rappel : Bientôt diplômé·e, tu t'apprêtes à chercher ton premier travail dans le domaine de la data et décides, pour ce faire, d'utiliser le web scraping afin de récupérer des annonces d'emploi et être alerté·e lorsqu'une offre adressée à un·e junior est publiée.

Scraper une page, c'est bien, mais le problème, c'est que les sites d'offres d'emploi comportent souvent non pas une, mais de nombreuses pages ! Il faut donc apprendre à ton robot-*scraper* à passer d'une page à une autre – c'est ce qu'on appelle le **crawling**.

Attention aux règles du RGPD sur le web scraping et le crawling ! Les avocats en parlent : [Web scraping et RGPD](https://www.plravocats.fr/blog/data-protection-rgpd/warning-web-scraping-et-rgpd). La CNIL aussi : [La réutilisation des données publiquement accessibles en ligne à des fins de démarchage commercial](https://www.cnil.fr/fr/la-reutilisation-des-donnees-publiquement-accessibles-en-ligne-des-fins-de-demarchage-commercial).
{:.alert-warning}

## Scraper plusieurs pages d'un site web

Dans ce cours, nous allons déconstruire le web scraping pour faire une fonction qui prenne plusieurs pages.

Commençons par le début : scraper une page !

```python
import requests
from bs4 import BeautifulSoup

# Fonction pour scraper une page
def scraper_page(url):
    '''
    Ceci est une fonction pour scraper une page web.
    Prend en entrée une chaîne de caractères (str) et retourne la liste des titres h2 de la page.
    '''
    response = requests.get(url)

    # On vérifie que le site réponde avant d'aller plus loin
    if response.status_code == 200:
        soup = BeautifulSoup(response.text, 'html.parser')
        titles = soup.find_all('h2')

        # On crée une liste vide pour stocker les titres
        data = []

        # On récupère le texte
        for title in titles:
            print(title.text)
            data.append(title.text)

        # On programme la sortie de la fonction avec le return : notre texte.
        return data  # Sous un format liste
    # Autrement, on affiche le message d'erreur.
    else:
        print(f"Erreur lors de la récupération de la page {url}.")
    # On peut aussi traiter le message d'erreur avec un "try" "except" si on connaît le message d'erreur.
```

Pour scraper plusieurs pages, nous allons tout simplement créer une fonction qui va itérer à partir de notre fonction de scraping pour un seul site.

```python
# Fonction principale pour scraper plusieurs pages
def scraper_pages(urls):
    for url in urls:
        scraper_page(url)

# Liste d'URLs à scraper
urls_to_scrape = [
    "https://example.com/page1",
    "https://example.com/page2",
    "https://example.com/page3"
]

# Appeler la fonction pour scraper les pages
scraper_pages(urls_to_scrape)
```

Ces trois URLs sont des exemples qui n'existent pas : le code affichera le message d'erreur pour chacune. Remplace-les par les pages du site que tu veux scraper.
{:.alert-info}

---

Pour réaliser le scraping de plusieurs pages, tu dois « faire sauter » ton robot d'url en url de façon programmatique. Rassure-toi, cela n'a rien de très compliqué ! Découvre comment faire en regardant [cette vidéo](https://www.youtube.com/watch?v=HCV6nEACQo4).

---

## Ressources

**Essentiel : Propagate Knowledge - Web Scraping using BeautifulSoup and Python - Part 4 - Indeed - Scrape many Pages**

Comment scraper plusieurs pages sur le célèbre site d'offre d'emploi Indeed, explication en vidéo.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=h5tfGLsUg7w)

**Essentiel : DigitalOcean - How To Scrape Web Pages with Beautiful Soup and Python 3**

Scraper plusieurs pages (partie « Retrieving Related Pages »), une explication écrite.

[https://www.digitalocean.com/community/tutorials/how-to-scrape-web-pages-with-beautiful-soup-and-python-3](https://www.digitalocean.com/community/tutorials/how-to-scrape-web-pages-with-beautiful-soup-and-python-3)
{:.alert-info}

## Challenge

### Scraper Chuck Norris sur plusieurs pages

Continue ton entraînement en scrapant des *Chuck Norris facts* à partir de cette adresse : [Chuck Norris facts FR](http://www.chucknorrisfacts.fr/facts/top/1).

1. Observe attentivement l'URL de la page 1. Essaye de passer à la page 2. Dans un notebook python, essaye de générer automatiquement les URL des 5 premières pages (avec une boucle par exemple ?)
2. Utilise BeautifulSoup pour scraper les facts et les notes des 5 premières pages, grâce aux URL que tu as générées. (*Nous pourrions faire les 100 ou 200 pages suivantes, mais ça risque d'entraîner une charge inutile pour ceux qui administrent ce serveur.*) Le résultat doit être dans un dictionnaire.
3. Crée un DataFrame contenant ces données, il doit donc posséder 2 colonnes et 99 lignes.
4. Crée une visualisation de la distribution des notes.

### Critères de réussite

- Les data utilisées proviennent de Chuck Norris facts.
- Le scraping est réalisé grâce à BeautifulSoup.
- Les facts et les notes des 5 premières pages sont récupérées.
- La visualisation demandée est présente.

---

[Voir la solution](solution){:.alert-info}
