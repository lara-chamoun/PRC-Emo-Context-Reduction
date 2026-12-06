# PRC-Emo context-window reduction

Organized historical Colab notebooks, based on the four supplied originals. Code cells and saved outputs are copied intact; Markdown headings and provenance have been added. These are not independently tested end-to-end notebooks. Some cells rely on prior runtime variables, Drive files or checkpoints; do not Run all blindly.

## Organization
1. Setup and preprocessing: environment, supplementary knowledge, retrieval and both window datasets.
2. Training: window 5 and window 2.
3. Evaluation: window-5 evaluation and final T4 statistical analysis.
4. Efficiency: training and inference token counts.
5. Archive: inconsistent historical window-2 L4 evaluation, explicitly not final evidence.

## External dependencies
Original repository: https://github.com/LiXinran6/PRC-Emo
Drive root: `/content/drive/MyDrive/PRC-Emo`. Original dataset, model weights, adapted scripts, processed prompts, checkpoints and final prediction files are not included in this ZIP. Obtain them separately with appropriate permissions. Final window-2 T4 evaluation execution is not present in the supplied notebooks; final prediction analysis is retained.

Before public release, inspect saved outputs for credentials, private paths and restricted IEMOCAP utterances. Check upstream licenses and dataset redistribution terms. Do not publish the archive as final evidence.
