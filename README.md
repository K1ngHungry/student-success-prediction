Base RF:
              precision    recall  f1-score   support

     Dropout       0.82      0.73      0.77       284
    Enrolled       0.54      0.35      0.43       159
    Graduate       0.78      0.93      0.85       442

    accuracy                           0.76       885
   macro avg       0.71      0.67      0.68       885
weighted avg       0.75      0.76      0.75       885


SMOTE:
              precision    recall  f1-score   support

     Dropout       0.86      0.72      0.79       284
    Enrolled       0.52      0.53      0.53       159
    Graduate       0.82      0.89      0.85       442

    accuracy                           0.77       885
   macro avg       0.73      0.72      0.72       885
weighted avg       0.78      0.77      0.77       885

SMOTE + Feature Engineering:
              precision    recall  f1-score   support

     Dropout       0.85      0.72      0.78       284
    Enrolled       0.52      0.57      0.54       159
    Graduate       0.83      0.88      0.85       442

    accuracy                           0.77       885
   macro avg       0.73      0.72      0.72       885
weighted avg       0.78      0.77      0.77       885

Balanced RF + Feature Engineering:
              precision    recall  f1-score   support

     Dropout       0.87      0.68      0.76       284
    Enrolled       0.44      0.66      0.53       159
    Graduate       0.85      0.82      0.83       442

    accuracy                           0.74       885
   macro avg       0.72      0.72      0.71       885
weighted avg       0.78      0.74      0.76       885

Balanced RF + SMOTE + Feeature Engineering:
              precision    recall  f1-score   support

     Dropout       0.85      0.70      0.77       284
    Enrolled       0.51      0.58      0.54       159
    Graduate       0.83      0.88      0.85       442

    accuracy                           0.77       885
   macro avg       0.73      0.72      0.72       885
weighted avg       0.78      0.77      0.77       885