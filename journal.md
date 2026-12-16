# TP - 04 — Maîtriser les fusions

## 14:57 - je pense que git va lancer les modifications à feature-a vers master. (l'heure est un peu apres la commande, à cause de l'ordre de la phrase dans le TP, je n'ai pas lit jusque le fin.)

```
 ~/Desktop/ESAIP/devOps/november/enonce/tp-04-fussions/merge-lab (master)
$ git lg
* 2921a1e (HEAD -> master) Ajouter journal.md
* fcd74fb (feature-a) Ajouter une ligne dans fichier.txt
* 7183ef1 Ajouter fichier.txt
```

## 4. Expliquez en une phrase pourquoi Git n'a pas créé de commit de fusion ici.
* Il n'y avait rien de fusionner parce que master - n'avait pas bougé. Donc git a seulement ajouter la nouvelle ligne de feature-a
## 6. 
```
$ git cat-file -p HEAD | grep parent
parent 791fa0d2f0ca36d0d3fcacff6d98e9240080d30c
parent 10181164b4c9ffff0869d4ccb744c0ecfb9b8830
```
* 2 parents

## 7.

```
~/Desktop/ESAIP/devOps/november/enonce/tp-04-fussions/merge-lab (master)
$ git lg
*   6309e4a (HEAD -> master) Merge branch 'feature-b' Merging as per TP instructions
|\
| * 1018116 (feature-b) Ajouter b.txt
* | 791fa0d Ajouter main2.txt
|/
* 2921a1e Ajouter journal.md
* fcd74fb (feature-a) Ajouter une ligne dans fichier.txt
* 7183ef1 Ajouter fichier.txt
```

## 8.

```
Hello, world!
Hello, World!
HELLO, WORLD!
<<<<<<< HEAD
Hello...
=======
Hello???
>>>>>>> feature-c

```

```
CONFLICT (content): Merge conflict in src/fichier.txt
Automatic merge failed; fix conflicts and then commit the result.

```

## 11.

```
git log --oneline --graph --all
* 5612fe1 (HEAD -> master) Fusioner master et feature-c
*   e65a391 Merge branch 'feature-c'
|\
| * 117e888 (feature-c) Modifier ligne 4 de feature-c
* | 346cb00 modifier fichier.txt de master
|/
* 2538dbd Mettre au jour journal.md
*   6309e4a Merge branch 'feature-b' Merging as per TP instructions
|\
| * 1018116 (feature-b) Ajouter b.txt
* | 791fa0d Ajouter main2.txt
|/
* 2921a1e Ajouter journal.md
* fcd74fb (feature-a) Ajouter une ligne dans fichier.txt
* 7183ef1 Ajouter fichier.txt
```

