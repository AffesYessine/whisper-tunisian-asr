# Whisper pour le dialecte tunisien — fine-tuning ASR

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

## 🇫🇷 Français

Fine-tuning de **Whisper** (OpenAI) pour la reconnaissance vocale de l'**arabe tunisien**, y compris le **code-switching** arabe tunisien / français, très fréquent à l'oral.

Seules des **données publiques** sont utilisées : le dataset [LinTO Tunisian Arabic](https://huggingface.co/datasets/linagora/linto-dataset-audio-ar-tn) de Linagora sur Hugging Face.

### Contenu

| Notebook | Rôle |
|---|---|
| `notebooks/01_whisper_finetune_tunswitchcs.ipynb` | Fine-tuning de Whisper medium sur le sous-ensemble **TunSwitchCS** (code-switching) : rééchantillonnage à 16 kHz, préparation des features et des labels, entraînement avec suivi du WER, sauvegarde du modèle |
| `notebooks/02_whisper_finetune_linto_all_subsets.ipynb` | Pipeline complet sur les **20 sous-ensembles** du dataset : analyse exploratoire, prétraitement audio, choix de la taille du modèle (tiny → large-v3), entraînement, évaluation WER, inférence sur un fichier audio |

### Lancer le projet

- Prévu pour un GPU (Google Colab T4 ou mieux) ; installez `requirements.txt`.
- Le notebook 01 peut partir de `openai/whisper-medium` ou d'un modèle déjà adapté au tunisien (voir la variable `MODEL_ID`).
- Pour tester l'inférence, remplacez le chemin du fichier audio d'exemple par le vôtre.

### Technologies

Python · PyTorch · Hugging Face Transformers, Datasets et Evaluate · jiwer (WER) · librosa · torchaudio

---

## 🇬🇧 English

Fine-tuning **OpenAI Whisper** for **Tunisian Arabic** speech recognition, including Tunisian Arabic / French **code-switching**. Only **public data** is used: Linagora's LinTO Tunisian Arabic dataset on Hugging Face.

- `01_whisper_finetune_tunswitchcs.ipynb`: Whisper medium fine-tuned on the TunSwitchCS code-switching subset (16 kHz resampling, WER tracking, model export).
- `02_whisper_finetune_linto_all_subsets.ipynb`: end-to-end pipeline on all 20 subsets (EDA, audio preprocessing, model size choice from tiny to large-v3, training, WER evaluation, inference).

---

**Auteur / Author:** Yessine AFFES — [LinkedIn](https://www.linkedin.com/in/yassine-affes/)
