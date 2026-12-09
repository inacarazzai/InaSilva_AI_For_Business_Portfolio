# InaSilva_AI_For_Business_Portfolio
Applied AI for Business Learning Portfolio – Hands-On Projects
Reflection section<br>
### What I Learned Across the Modules<br>

This course helped me understand how each step of a machine learning project affects the final result. I started by reviewing the machine learning workflow and learning how to evaluate classification models. The Support Vector Machines project showed me how feature scaling and kernel selection can affect performance. Working with decision trees helped me see how a model makes decisions and how limiting tree depth can help control overfitting. In the dimensionality reduction project, I used PCA to reduce the number of features and examined how much variance the selected components retained. The neural network and natural language processing projects gave me practice monitoring training and validation performance and preparing text for classification.<br>

My SMS spam detection project brings several of these skills together. I used `CountVectorizer` to turn messages into numerical features, trained a neural network, and used a confusion matrix to see which types of mistakes the model made. A legitimate message marked as spam can cause someone to miss important information, while spam that reaches the inbox can expose someone to unwanted or deceptive content. That project helped me see why precision and recall matter alongside accuracy.<br>

### Skills Developed<br>

- **Data preprocessing** — Prepared datasets, scaled numerical features for SVMs, and converted SMS messages into numerical features using `CountVectorizer`.<br>
- **Model training and tuning** — Worked with classifiers, experimented with SVM kernels and hyperparameters, and used early stopping during neural network training.<br>
- **Model evaluation** — Interpreted confusion matrices and used precision, recall, F1-score, and ROC-AUC to assess classification performance.<br>
- **Dimensionality reduction** — Applied PCA, examined explained variance, and visualized data in two dimensions.<br>
- **Data visualization** — Created heatmaps, scatterplots, and training and validation curves to explore data and communicate model behavior.<br>

### Preparation for Real-World Machine Learning<br>

These projects taught me to choose evaluation metrics based on the decision a model will support. In my work in release management, I could apply this lesson when evaluating a model that flags high-risk releases. I would track how many releases with significant issues the model flags and how often it sends routine releases for extra review. I would also check how consistently teams record dependencies, testing outcomes, and rollback reasons, since those records would shape what the model learns. That would help me explain to stakeholders where the model could support release planning and where the team would still need to review the details.<br>

## AI Statement<br>

I used ChatGPT to clarify concepts, troubleshoot Python code in Google Colab, and revise explanations in my notebooks. For example, I used it to better understand explained variance in PCA, early stopping in neural networks, and how to interpret classification errors in a confusion matrix. I ran the code, reviewed the outputs, and checked that my explanations reflected the results shown in the notebooks.<br>

## Projects Completed in This Course<br>

1. **Project 1 — Chapter 1: Machine Learning Review**<br>
2. **Project 2 — Chapter 3: Classification**<br>
3. **Project 3 — Chapter 5: Support Vector Machines**<br>
4. **Project 4 — Chapter 6: Decision Trees**<br>
5. **Project 5 — Chapter 8: Dimensionality Reduction**<br>
6. **Project 6 — Chapter 10: Artificial Neural Networks**<br>
7. **Project 7 — Chapter 16: Natural Language Processing**<br>

## Link to the Project Notebooks<br>
https://drive.google.com/drive/folders/18r82I7Z4kaewdpiFkgudRVLObUVe6ID2?usp=sharing
