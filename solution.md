---
title: "Web Scraping 2 - Scraper plusieurs pages - Solution"
description: "Apprends à faire passer ton robot de page en page (crawling) pour scraper plusieurs pages web avec requests et BeautifulSoup."
show_toc: true
parent: "Web Scraping 2 - Scraper plusieurs pages"
---

Voici une solution au challenge. Ce n'est pas la seule possible : si tu obtiens le même DataFrame, ton code est tout aussi valable ! Le classement des facts évolue avec les votes : tes notes seront sans doute un peu différentes.

## 1. Générer les URL des 5 premières pages

Quand on passe à la page 2, seul le numéro à la fin de l'URL change : `http://www.chucknorrisfacts.fr/facts/top/2`. On peut donc construire les URL avec une boucle.

```python
base_url = "http://www.chucknorrisfacts.fr/facts/top/"
urls = []
for numero_page in range(1, 6):
    urls.append(base_url + str(numero_page))
print(urls)
# ['http://www.chucknorrisfacts.fr/facts/top/1', 'http://www.chucknorrisfacts.fr/facts/top/2', 'http://www.chucknorrisfacts.fr/facts/top/3', 'http://www.chucknorrisfacts.fr/facts/top/4', 'http://www.chucknorrisfacts.fr/facts/top/5']
```

`range(1, 6)` va de 1 à 5 : la borne de fin est exclue.

## 2. Scraper les 5 pages dans un dictionnaire

On reprend le code de la ressource précédente dans une fonction qui scrape une page, puis on l'appelle pour chaque URL.

```python
import time
import requests
from bs4 import BeautifulSoup
import pandas as pd
import matplotlib.pyplot as plt

def note_en_nombre(texte):
    return float(texte.strip().strip('()').split('/')[0])

def scraper_page(url):
    response = requests.get(url)
    if response.status_code != 200:
        print(f"Erreur {response.status_code} pour la page {url}")
        return {}
    soup = BeautifulSoup(response.text, 'html.parser')
    facts_page = {}
    for bloc in soup.select('div.col-md-8 > div.card'):
        blague = bloc.find('p').text.strip()
        facts_page[blague] = note_en_nombre(bloc.find('span').text)
    return facts_page

facts = {}
for url in urls:
    facts.update(scraper_page(url))
    time.sleep(1)
```

- `update` ajoute au dictionnaire `facts` les blagues de chaque page.
- `time.sleep(1)` attend une seconde entre deux requêtes, pour ne pas surcharger le serveur.

## 3. Créer le DataFrame

```python
df = pd.DataFrame({'blague': facts.keys(), 'note': facts.values()})
print(df.shape)
# (99, 2)
```

Pourquoi 99 lignes et pas 100 (5 pages de 20 facts) ? Un même fact apparaît deux fois sur le site, sous deux numéros différents. Comme les blagues sont les clés du dictionnaire, la seconde écrase la première.
{:.alert-info}

## 4. Visualiser la distribution des notes

```python
plt.hist(df['note'], bins=10)
plt.xlabel('Note (sur 10)')
plt.ylabel('Nombre de facts')
plt.title('Distribution des notes des Chuck Norris facts')
plt.show()
```

![](images/distribution-des-notes.png)

Les 5 premières pages du top regroupent les facts les mieux notés : la plupart des notes sont entre 8,2 et 8,3, et seuls quelques facts dépassent 8,4.
