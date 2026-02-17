# AI-ML-internship-task-16
1. What are Hyperparameters?
In machine learning, we distinguish between Parameters and Hyperparameters:
 * Parameters: These are learned by the model during training (e.g., weights in a linear regression or the split points in a decision tree). You don't set these manually.
 * Hyperparameters: These are the "settings" you define before training starts. They control the learning process itself.
   * Example (Random Forest): n_estimators (how many trees to build) or max_depth (how deep each tree can go).
   * Analogy: If a model is a student learning for an exam, hyperparameters are the study environment (lighting, desk height, study hours) that you set up to help them learn better.
2. Why is GridSearchCV used?
GridSearchCV stands for "Grid Search Cross-Validation." It is an automated way to find the optimal combination of hyperparameters.
 * The "Grid": You provide a list of values for different hyperparameters. The tool creates a "grid" of every possible combination.
 * The Search: It trains the model for every single combination in that grid.
 * The Goal: It identifies which specific combination yields the highest accuracy (or lowest error) so you don't have to guess.
3. What is Cross-Validation (CV)?
Cross-validation is a technique used to protect against overfitting (where a model performs well on training data but poorly on new data).
 * How it works (5-Fold CV): The training data is split into 5 equal parts (folds).
 * The model is trained 5 times. Each time, it uses 4 folds for training and 1 fold for testing (validation).
 * The final score is the average of those 5 runs.
 * Benefit: It ensures the model’s performance isn't just a "lucky shot" based on a specific subset of data.
4. Why Tuning on Test Data is Wrong?
This is a common interview trap! You should never use your test set to tune hyperparameters.
 * Data Leakage: If you use the test set to pick the best hyperparameters, the model has "seen" the test set indirectly. The test set is no longer an unbiased judge.
 * False Confidence: Your model will look like it has 99% accuracy on the test set, but when you deploy it to real-world data, it will likely fail because it was "tuned" specifically to pass that one specific test.
