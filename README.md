# MLChessPlayer

Chess ML Upgrade — Quick Start
==============================

Files created:
- train_chess_eval.py : Train an MLP model on the Kaggle chess evaluations dataset.
- ml_eval.py          : Drop-in evaluator and move selector for your app.

Steps:
1) In your Jupyter environment:
   pip install python-chess scikit-learn joblib pandas numpy

2) Download the Kaggle CSV locally (from https://www.kaggle.com/datasets/ronakbadhe/chess-evaluations)
   Suppose it's at /path/to/chessData.csv

3) Train:
   python train_chess_eval.py --csv /path/to/chessData.csv --outdir ./artifacts

4) Integrate (inside your Chess_Minimax.ipynb or app code):
   from ml_eval import MLEvaluator, select_best_move
   ml = MLEvaluator(model_dir="./artifacts")

   # Replace your evaluate_board_raw with:
   def evaluate_board_raw(board):
       return ml.evaluate_board(board)

   # To select a move without Minimax (1-ply ML chooser):
   move = select_best_move(board, ml)

Artifacts:
- ./artifacts/scaler.pkl
- ./artifacts/model.pkl
- ./artifacts/meta.json
