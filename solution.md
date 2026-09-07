---
title: "Terminal 3 - Entrées-sorties et redirections - Solution"
description: "Solution du challenge de la ressource Terminal 3"
show_toc: true
parent: "Terminal 3 - Entrées-sorties et redirections"
---

## Solution du challenge

### 1.php_france_2019.csv — Nombre de alumni PHP en France en 2019

```bash
grep "PHP" alumni.csv | grep ",France," | grep ",2019," | wc -l > php_france_2019.csv
```

**Explication :**
- `grep "PHP"` : filtre les lignes contenant "PHP"
- `grep ",France,"` : ne garde que les lignes où le pays est "France"
- `grep ",2019,"` : ne garde que les lignes de l'année 2019
- `wc -l` : compte le nombre de lignes résultantes
- `> php_france_2019.csv` : redirige le résultat dans le fichier

---

### 2. javascript_biarritz_toulouse.csv — Alumni JavaScript à Biarritz et Toulouse

```bash
grep "JavaScript" alumni.csv | grep -E "Biarritz|Toulouse" > javascript_biarritz_toulouse.csv
```

**Explication :**
- `grep "JavaScript" alumni.csv` : filtre les alumni JavaScript
- `grep -E "Biarritz|Toulouse"` : ne garde que ceux de Biarritz OU Toulouse (`-E` pour l'expression régulière étendue)
- `> javascript_biarritz_toulouse.csv` : redirige dans le fichier

---

### 3. history.txt — Historique des commandes

```bash
history | tail -n 20 > history.txt
```

**Explication :**
- `history` : affiche l'historique des commandes tapées
- `|` : pipe — redirige la sortie de `history` comme entrée de `tail`
- `tail -n 20` : ne garde que les 20 dernières lignes (ajuster le nombre selon le nombre de commandes utilisées)
- `> history.txt` : redirige le résultat dans le fichier
