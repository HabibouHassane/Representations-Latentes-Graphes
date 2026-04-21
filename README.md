# Analyse Topologique de l'Espace Latent

Ce projet est une preuve de concept (PoC) explorant comment structurer des données textuelles non structurées sous forme de graphes pour faciliter le raisonnement par analogie. L'idée est de passer d'une simple liste de documents à une "mémoire relationnelle" permettant d'identifier des cas types ou des anomalies.

## 📌 Vision du projet
L'objectif est de répondre à deux problématiques majeures rencontrées lors de mes expériences en Data Science : l'opacité des modèles d'embeddings et leur fragilité face aux cas atypiques. En transformant l'espace latent en graphe, on peut mathématiquement isoler des "prototypes" (nœuds centraux) et des "singularités" (nœuds isolés).

## 🛠️ Approche technique

Le pipeline se décompose en quatre étapes clés :

1. **Encodage Sémantique** : Utilisation de `Sentence-BERT` (modèle `all-MiniLM-L6-v2`) pour transformer le texte en vecteurs denses (384 dimensions).
2. **Construction du Graphe** : Modélisation d'un graphe de proximité via `NetworkX`. Une arête est créée entre deux documents si leur similarité cosine dépasse un seuil critique (ajusté ici à 0.45).
3. **Analyse de Centralité** : Calcul du degré de centralité pour distinguer :
   - Les **Cas Prototypiques** : les hubs du graphe, représentant les "cas d'école".
   - Les **Singularités** : les documents isolés représentant des situations atypiques.
4. **Visualisation UMAP** : Réduction de dimension pour projeter la topologie globale de l'espace et valider visuellement la cohérence des clusters sémantiques.

## 🔍 Focus sur l'Explicabilité (XAI)
Pour ne pas rester sur une "boîte noire", j'ai intégré une fonction d'explicabilité locale. Elle permet, pour chaque lien entre deux documents, d'extraire les concepts clés communs (via TF-IDF). 
*Exemple de résultat obtenu :* Pour deux documents reliés sur le thème de l'athéisme, le modèle identifie des piliers communs comme `['god', 'atheist', 'existence']`.

## 🚀 Installation & Utilisation
Le projet est contenu dans un notebook Jupyter unique.

```bash
pip install sentence-transformers networkx umap-learn matplotlib seaborn scikit-learn