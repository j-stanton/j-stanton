## Hey, I'm James 👋

I'm a data engineer in South Africa, working my way into AI engineering.

### What I've been up to

- Finished a research project testing whether a time-series foundation model can predict ICU outcomes without any fine-tuning
- Building a local chatbot and tinkering with a custom agent
- Making bots for things I care about, like F1 and keeping the family group chat organised

### Stuff I use

- **ML and AI:** Python, PyTorch, TensorFlow/Keras, scikit-learn, LightGBM, TimesFM, LLMs via OpenRouter
- **Web:** JavaScript, Node.js, Vue 3, React
- **Infra:** Docker, MySQL
- **Once upon a time:** C++

### Things I've built

**[tsfm-icu](https://github.com/j-stanton/tsfm-icu)** · my research project

Can Google's TimesFM 2.5 predict ICU mortality, sepsis and acute kidney injury straight out of the box? I tested it zero-shot and with up to 20 example patients in its context, against LightGBM, an LSTM and logistic regression on MIMIC-III, all scored on the same held-out patients. Spoiler: the supervised models still win. LightGBM hit 0.85 AUROC on mortality versus 0.67 for zero-shot TimesFM, and adding examples to the context didn't help.

**[superbru-f1-bot](https://github.com/j-stanton/superbru-f1-bot)**

An LLM that makes my F1 predictions for me. It pulls sessions, results and standings from OpenF1 into MySQL (running in Docker), sends each race weekend to a model through OpenRouter for pole, top 10 and fastest lap, and scores the picks once the results are in. There's a Vue dashboard where I lock in a set of picks, and an hourly sync keeps the results up to date.

**[nba-dimensionality-reduction](https://github.com/j-stanton/nba-dimensionality-reduction)**

Squashed 2022-23 NBA player stats down to two dimensions with an autoencoder, then clustered players into archetypes with a self-organising map and k-means. A lot of the work was cleaning messy stats so the numbers actually added up.

**[heart-failure-prediction](https://github.com/j-stanton/heart-failure-prediction)**

A small PyTorch neural net that predicts heart disease from 918 patient records, plus experiments tuning batch size, epochs and learning rate.

**[terra (GenoQuiz)](https://github.com/j-stanton/terra)** · [play it](https://j-stanton.github.io/terra/)

Nine geography games in one Vue 3 app, from a daily mystery-outline puzzle to Border Hop, where you cross the world one land border at a time. It all runs in the browser, with tests for the game logic and automatic deploys to GitHub Pages.

### Cooking right now

- **South Africa Monitor**

### Say hi

- **LinkedIn:** [james-stanton-dev](https://www.linkedin.com/in/james-stanton-dev/)
