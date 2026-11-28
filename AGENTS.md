# AGENTS.md — Med-Prep (mémoire de travail du projet)

Ce dépôt contient l'application **Med-Prep** : une application web statique de QCM de révision médicale.
Toute la base de questions est stockée **en dur dans `index.html`**, dans `const INITIAL_QUESTIONS = [ … ];`.
Les matières sont définies juste avant dans `const INITIAL_SUBJECTS = [ … ];`.

## Dépôt et workflow

- Chemin local : `/home/zty/med-prep-app`
- Git : `https://github.com/jaikasler-ai/de.git`, branche `main`
- **Toujours committer et pousser** après chaque modification :
  ```bash
  git add index.html && git commit -m "..." && git push origin main
  ```
- Ne jamais relancer un script d'import déjà appliqué : risque de doubler les QCM.
- Vérifier après chaque import : nombre de QCM, IDs uniques, compteurs `qcmCount`, chapitre/série présents.

## Matières (subjectId)

| ID | Matière |
|----|---------|
| `s1` | UE 1 Biologie Moléculaire & Cellulaire |
| `s2` | UE 2 Immunologie |
| `s4` | UE 4 Imagerie Médicale & Biophysique |
| `s7` | UE 7 Santé Publique & Épidémiologie |
| `s8` | UE 8 Biochimie |
| `s9` | UE 9 Neurosciences |
| `s10` | UE Biostatistiques |
| `s11` | UE 1.2 Biologie Cellulaire |
| `s12` | UE SHS |
| `s_ccb` | UE CCB - Concours Blanc |

Les fiches appartiennent parfois à une UE surprenante : **les fiches d'imagerie/biophysique sont en `s4`**, pas en `s7`. La fiche « qcm clonage » est en `s1`. Les fiches TD 1/2/3 d'immunologie sont en `s2`.

## Structure d'un QCM

Format JSON d'un enregistrement dans `INITIAL_QUESTIONS` :

```js
{
  id: "ue2_cm_f8_069",              // ID unique
  subjectId: "s2", subject: "UE 2 Immunologie",
  chapter: "Fiche n°8 - …pdf",      // nom EXACT, inchangé
  year: 2026, difficulty: "Moyen",
  tags: ["UE 2", "Immunologie", ...],
  statement: "Énoncé, avec TABLEAU DES DONNÉES si besoin",
  answers: [
    { id: "a", text: "…", correct: true,
      factuallyCorrect: true, explanation: "A. Vrai — …" }
  ],
  itemExplanations: ["A. Vrai — …", …],
  explanation: "Réponses exactes : ACD. …",
  preserveAnswerOrder: true
}
```

Champs optionnels selon le type :
- `image: { "url": "src/assets/images/...png", "alt": "…" }`
- DP : `isDp: true`, `dpId`, `dpTitle`, `dpStep`, `dpTotalSteps`, `commonStatement`, `subStatement`
- `sourceQuestionNumber` pour garder le numéro d'origine du document

## Règles d'import

1. **Respecter les consignes du PDF/capture à la lettre** : clés du corrigé, formulation des affirmations, ordre des QCM.
2. **Corrigés détaillés obligatoires** : chaque affirmation porte `A. Vrai — justification` ou `A. Faux — justification`. Interdire les explications génériques du type « Proposition retenue dans le corrigé ».
3. **Tableaux** : intégrer les données dans l'énoncé sous la forme `TABLEAU DES DONNÉES :\n• …` ou un tableau texte `Proposition | Correction | Explication`.
4. **DP / dossiers progressifs** : conserver **l'énoncé commun, le tableau et l'image au début de chaque QCM** (`statement` = énoncé commun + question).
5. **Doublons CCB** : créer des IDs distincts préfixés `ue_ccb_…`, chapitre dédié, mêmes textes/correctifs que l'original.
6. Mettre à jour le `qcmCount` de chaque matière concernée.
7. Si une image est mentionnée mais absente du document, l'indiquer explicitement dans l'énoncé (`[image non fournie]`).
8. Quand un PDF et une image générée classent les options dans un ordre différent, **suivre l'ordre des options de l'image affichée** et le vérifier en zoomant.

## Séries / chapitres créés (à ne pas renommer)

- `s4` : 24 QCM tutorat 2026-2027 (`ue4_biophys_tut2627_q01…q24`) + doublons CCB `ue_ccb_biophys_tut2627_q01…q24`, série CCB **`Tutorat QCM 2026 2027 QCM de biophysique`**
- `s2` : série CCB **`ed 2026 2027 neuro`**, **`bio cell qcm des prof`**, **`shs pro entrainement`**, **`Tutorat QCM 2026 2027 QCM de biophysique`**
- `s11` : fiche **`Fiche n°10 - Cartes de restriction.pdf`**, séries `dp_carte_s1` … `dp_carte_s5` (15 QCM illustrés, un ID par carte A–E)
- `s1` : fiche **`qcm clonage`** (10 DP × 3 QCM, `ue1_clonage_dp{N}q{1..3}`), avec séquences, tableaux de calcul et tableaux `Proposition | Correction | Explication`
- `s2` : QCM CM2→CM11 importés (`ue2_cm_f{NN}_…`), fiche TD 2 (`ue2_td2_elisa_q01…q06`)

## Corrections strictes (retour d'expérience)

- Le user veut une **correction stricte** : même quand une affirmation paraît fausse biologiquement, si le corrigé dit « vert », on la met vraie (et inversement).
- Vérifier la cohérence **clé ↔ `correct` ↔ `itemExplanations` ↔ `explanation`** après chaque correction.
- Quand une correction porte sur une lettre affichée à l'écran, reconnaître que l'app peut afficher les options dans un ordre différent de l'ordre stocké (`preserveAnswerOrder` absent) : retrouver l'affirmation par son texte, pas par sa lettre.
- Pour les QCM « où il manque l'énoncé », reconstruire l'énoncé avec les données et le tableau nécessaires pour pouvoir répondre.
- Les images de cartes de restriction sont dans `src/assets/images/qcm_carte_fig_*.png`.

## Pièges connus

- Ne pas confondre `s1` (UE 1 Biologie Moléculaire & Cellulaire) et `s11` (UE 1.2 Biologie Cellulaire).
- Les champs `qcmCount` peuvent ne pas être égaux au nombre réel de QCM ; les incrémenter du nombre ajouté sans les recalculer.
- Les scripts d'import (dans `/home/zty/`, hors dépôt) écrivent directement `index.html` : ne pas les relancer sur une base déjà importée.
- Le CSS/JS de l'app est dans le même fichier `index.html` ; une erreur de syntaxe JS casse toute l'application. Tester avec `new Function('return [' + … + '];')()` après modification.
