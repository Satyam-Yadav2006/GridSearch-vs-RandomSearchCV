GridSearchCV

Ye har possible combination ko try karta hai.

params = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, 20]
}

Total combinations:

3 × 3 = 9 combinations

GridSearchCV → saare 9 combinations try karega.

🔹 RandomizedSearchCV

Ye given distributions/ranges me se random combinations select karke try karta hai.

params = {
    'n_estimators': [50, 100, 200, 300, 500],
    'max_depth': [5, 10, 20, 30, None]
}

Agar:

RandomizedSearchCV(
    model,
    param_distributions=params,
    n_iter=5,
    cv=5
)

toh ye randomly 5 combinations try karega, instead of all 25.

⚡ Main Difference
⚡ 
	GridSearchCV	RandomizedSearchCV
Search	Every combination	Random combinations
Speed	🐢 Slow	⚡ Faster
Large parameter space	Not ideal	Very useful
Control	Exhaustive	n_iter se control
Best when	Few parameters	Many parameters
