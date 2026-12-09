# RNN Model
## Dataset
The dataset used is Daily Weather Dataset from Kaggle.
## Preprocessing
1. The data type of the Formatted Date column is changed to datetime.
2. The columns are renamed.
3. The dataset is checked for duplicate rows. 24 duplicate rows were identified. The duplicate rows were removed keeping only the first occurrence.
4. Except columns date, temperature, wind speed and pressure, all other columns are removed.
5. The dataset is checked for missing values. No missing values were identified in the dataset.
6. The rows containing value 0 for humidity and pressure columns are removed.
7. The data is sorted in chronological order.
8. The date column is made the index of the dataset.
9. The hourly readings are resampled to daily averages.
10. The values are normalized using MinMaxScaler.
11. Time sequences are created with an interval of 7 days.
12. The data is split into train, test and validation splits.
## Training the model
RNN model is trained on the dataset. The model achieved a R2 score of 93.41%.
## Evaluating the model
The Mean Absolute Error, Root Mean Squared Error and R2 score of the model was evaluated using the test data.
