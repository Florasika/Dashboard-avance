# 🎛️ Jour 5 / 10 — Power BI : Dashboard Avancé & Publication

> **Série : 10 Days of Power BI** · Jour 5/10  
> Concepts : Bookmarks · Boutons navigation · Mise en page pro · Tooltips · Publication Power BI Service

---

## 📁 Fichiers du projet

```
day-05-dashboard-avance/
│
├── dashboard_powerbi_j5.xlsx
│   ├── Ventes       ← 294 transactions
│   ├── Produits     ← 5 produits
│   ├── Clients      ← 30 clients
│   ├── Vendeurs     ← 5 vendeurs
│   └── Calendrier   ← 366 jours 2024
└── README.md
```

---

## 🚀 Connexion & Modèle

```
1. Obtenir des données → Excel → dashboard_powerbi_j5.xlsx
2. Cocher les 5 feuilles → Charger
3. Vue Modèle → créer les 4 relations :
   Produits[ID Produit]  → Ventes[ID Produit]
   Clients[ID Client]    → Ventes[ID Client]
   Vendeurs[ID Vendeur]  → Ventes[ID Vendeur]
   Calendrier[Date]      → Ventes[Date]
4. Marquer Calendrier comme table de dates
```

---

## 🔑 ÉTAPE 1 — Mesures DAX nécessaires

```
Clic droit sur Ventes → Nouvelle mesure (pour chacune)
```

```dax
CA Total         = SUM(Ventes[Montant])
Marge Brute      = SUM(Ventes[Montant]) - SUM(Ventes[Coût Total])
Taux de Marge    = DIVIDE([Marge Brute], [CA Total], 0)
Nb Transactions  = COUNTROWS(Ventes)
CA YTD           = TOTALYTD([CA Total], Calendrier[Date])
CA Mois Préc     = CALCULATE([CA Total], PREVIOUSMONTH(Calendrier[Date]))
Variation %      = DIVIDE([CA Total] - [CA Mois Préc], [CA Mois Préc], 0)
Atteinte Obj     = DIVIDE([CA Total], SUM(Vendeurs[Objectif Annuel]), 0)
```

---

## 🔑 ÉTAPE 2 — Construire les 4 pages du rapport

### Page 1 — Vue Globale

```
Clic droit sur l'onglet "Page 1" → Renommer → "Vue Globale"

Visuels :
1. 4 Cartes KPI (haut) :
   → CA Total · Marge Brute · Taux de Marge · Nb Transactions

2. Histogramme CA par Catégorie (milieu gauche) :
   → Axe X : Produits[Catégorie]
   → Axe Y : [CA Total]
   → Couleur : Produits[Catégorie]

3. Courbe Évolution mensuelle (milieu droite) :
   → Axe X : Calendrier[Mois YYYY-MM]
   → Axe Y : [CA Total] + [CA YTD] (axe secondaire)

4. Segment Trimestre (bas) :
   → Clients[Segment] → style : boutons tiles
```

---

### Page 2 — Performance Vendeurs

```
Clic droit → Ajouter une page → "Performance Vendeurs"

Visuels :
1. Graphique à barres horizontal CA par Vendeur :
   → Axe Y : Vendeurs[Nom]
   → Axe X : [CA Total]
   → Mise en forme conditionnelle :
     Format → Couleurs des données → Mise en forme conditionnelle
     → Règle : vert si [Atteinte Obj] >= 1, rouge sinon

2. Jauge Atteinte Objectif globale :
   → Visualisations → Jauge
   → Valeur : [CA Total]
   → Valeur cible : SUM(Vendeurs[Objectif Annuel])
   → Valeur max : SUM(Vendeurs[Objectif Annuel]) * 1.2

3. Tableau détail vendeurs :
   → Vendeurs[Nom] · [CA Total] · [Atteinte Obj] · [Nb Transactions]
   → Format % sur Atteinte Obj
```

---

### Page 3 — Analyse Clients

```
Clic droit → Ajouter une page → "Analyse Clients"

Visuels :
1. Carte choroplèthe (si région reconnue) :
   → Visualisations → Carte
   → Emplacement : Clients[Région]
   → Taille : [CA Total]

2. Anneau Répartition par Segment :
   → Légende : Clients[Segment]
   → Valeurs : [CA Total]

3. Tableau Top Clients :
   → Clients[Nom] · [CA Total] · [Nb Transactions]
   → Filtrer Top 10 par [CA Total]
```

---

### Page 4 — Analyse Produits

```
Clic droit → Ajouter une page → "Analyse Produits"

Visuels :
1. Matrice CA par Produit × Trimestre :
   → Visualisations → Matrice
   → Lignes : Produits[Nom]
   → Colonnes : Calendrier[Trimestre]
   → Valeurs : [CA Total]
   → Format → Mise en forme conditionnelle → Échelle de couleurs

2. Graphique en nuage de points :
   → Axe X : [Taux de Marge]
   → Axe Y : [CA Total]
   → Légende : Produits[Catégorie]
   → Taille : [Nb Transactions]
```

---

## 🔑 ÉTAPE 3 — Bookmarks (Signets)

Les bookmarks sauvegardent l'état exact d'un rapport — filtres actifs, visuel affiché, zoom.

```
Affichage → Signets → Ajouter un signet

Créer 3 signets sur la Page "Vue Globale" :
1. Filtre T1 actif → nommer "T1 - Janvier à Mars"
2. Filtre T2 actif → nommer "T2 - Avril à Juin"
3. Sans filtre     → nommer "Vue complète 2024"

Utilisation :
→ Affichage → Signets → cliquer un signet = état restauré instantanément
```

---

## 🔑 ÉTAPE 4 — Boutons de navigation entre pages

```
Insertion → Boutons → Navigateur de pages
→ Power BI crée automatiquement un bouton par page

OU créer manuellement :
Insertion → Boutons → Vide
→ Format du bouton :
   Texte : "→ Vendeurs"
   Action : Activer → Type : Navigation entre pages → Page cible : Performance Vendeurs
   Style : remplissage bleu, texte blanc, coins arrondis

Répéter pour chaque page cible
→ Placer les boutons en haut de chaque page pour la navigation
```

---

## 🔑 ÉTAPE 5 — Tooltips personnalisés (Info-bulles)

```
1. Créer une nouvelle page → renommer "Tooltip Vendeur"
   Format de la page → Type de page → Info-bulle → Activer

2. Sur cette page de tooltip :
   → Ajouter un graphique en barres CA par Mois pour le vendeur survolé
   → Taille : petite (300×200px recommandé)

3. Sur la page principale, cliquer sur le visuel Vendeurs :
   → Format → Info-bulle → Type : Page de rapport → Page : Tooltip Vendeur

Résultat : survoler un vendeur dans le graphique principal
→ une mini-vue de son évolution mensuelle apparaît
```

---

## 🔑 ÉTAPE 6 — Mise en forme professionnelle

### Thème personnalisé
```
Affichage → Thèmes → Personnaliser le thème actuel
→ Couleurs :
   Première : #0EA5E9  (bleu)
   Deuxième : #00C96E  (vert)
   Troisième: #F97316  (orange)
   Quatrième: #8B5CF6  (violet)
→ Texte : Calibri, 11pt
→ Appliquer → Tous les visuels s'adaptent
```

### En-tête de rapport
```
Insertion → Zone de texte
→ Titre : "📊 Performance Commerciale 2024"
→ Taille : 20pt, gras
→ Sous-titre : "Données actualisées au 31/12/2024"
→ Taille : 11pt, italique, gris
```

### Arrière-plan de page
```
Format → Arrière-plan de la page → Couleur : #F8FAFC (gris très clair)
```

---

## 🔑 ÉTAPE 7 — Publier sur Power BI Service

```
1. Sauvegarder le fichier .pbix (Fichier → Enregistrer)

2. Accueil → Publier
   → Connexion avec compte Microsoft requis
   → Choisir l'espace de travail : "Mon espace de travail"
   → Publier

3. Ouvrir dans le navigateur :
   → app.powerbi.com
   → Trouver le rapport dans "Mon espace de travail"

4. Partager :
   → Fichier → Partager → Générer un lien
   → Copier le lien pour le mettre dans le README GitHub
```

---

## 💡 Raccourcis utiles

| Action | Raccourci |
|--------|-----------|
| Ajouter un signet | Alt+B |
| Mode focus sur un visuel | Alt+Entrée |
| Aligner les visuels | Format → Aligner |
| Verrouiller un visuel | Clic droit → Verrouiller |
| Mode mobile | Affichage → Disposition mobile |


---

⭐ **Si ce projet t'aide, mets une étoile !**
