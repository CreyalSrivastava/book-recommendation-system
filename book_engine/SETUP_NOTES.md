# Book Recommender Engine — Restart Notes

## How to run locally later
1. Open VS Code in `C:\Users\creya\OneDrive\Desktop\book-recommender-engine`.
2. Open a terminal (`Ctrl + Shift + `` ` ``).
3. Activate virtual environment:
   `.\venv\Scripts\Activate.ps1`
4. Ensure MongoDB Windows service is running (port `27017`). Database: `book_recommender_db`, collection: `core_book` (10,000 books imported).
5. Start Django:
   `python manage.py runserver`
6. Open `http://127.0.0.1:8000/` in Chrome.

## ML Models
- Saved in `ml_models/saved_models/` (`books_df.pkl`, `knn_model.pkl`, `pearson_similarity.pkl`, `centered_cosine.pkl`, `user_item_matrix.pkl`).
- Re-train collaborative models if needed: `python ml_models\train_collaborative.py`
