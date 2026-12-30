ShopSmart Purchase Prediction

A machine learning project that predicts whether an online store visitor will buy something based on their browsing behavior.

Dataset

• 12,330 visitor sessions and 18 features (page visits, time spent, bounce/exit rates, page values, month, visitor type).
• Target (Revenue): 15.5% buyers, 84.5% non-buyers.

Steps

• EDA: Checked data health (no missing values), class imbalance, and key differences between buyers and non-buyers.
• Preprocessing: One-hot encoded Month and VisitorType, converted booleans to 0/1, and applied an 80/20 stratified split.
• Model: Built a Decision Tree Classifier and used pre-pruning (max_depth=6, min_samples_leaf=30, class_weight="balanced") to improve performance.

Results

• Baseline Decision Tree: F1 = 0.54
• Pruned Decision Tree: F1 = 0.65 (Benchmark: 0.55)

Tools

Python, Pandas, Matplotlib, Seaborn, Scikit-learn