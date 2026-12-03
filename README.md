# Spam_Decision_Tree_Random_Forest
Spam classification in Google Colab: Decision Tree vs Random Forest on a fictional spam dataset. 
# Spam Classification — Decision Tree vs Random Forest

Beginner Google Colab exercise: predict `is_spam` (1 = spam, 0 = normal) from 5 simple features made from text: `message_length`, `has_free`, `has_win`, `exclamation_count`, `has_link`.


## Summary

- Split: 75% train / 25% test, `random_state=42, stratify=y`
- Decision Tree: `max_depth=3`
- Random Forest: `n_estimators=100, max_depth=4`
- Compared on the **same test set** using accuracy, precision, recall, F1 for spam.

**Key lessons:**
- Higher recall does NOT guarantee higher precision — they trade off.
- False positive (marking good mail as spam) can hide important messages.
- Words like "free" / "win" appear in legit emails too, so keyword rules alone are not enough.
- A serious filter would use text vectorization (e.g. TF-IDF), not just 5 keyword features.

1. Click Open in Colab
2. Upload `spam_messages.csv` (Files → Upload)
3. Runtime → Run all
