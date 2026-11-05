# Introduction to Machine Learning

## 1. What is Machine Learning?

Machine Learning (ML) is a field of Artificial Intelligence in which a computer system learns patterns from data and uses those patterns to make predictions or decisions, instead of being programmed with a separate rule for every situation.

**Example:** Instead of writing rules to estimate a house price, we provide historical house data (area, location, bedrooms, price). An ML algorithm learns relationships from those examples and predicts prices for new houses.

## 2. Traditional Programming vs Machine Learning

| Traditional programming | Machine learning |
|---|---|
| Data + explicitly written rules → output | Data + known examples/labels → learned model |
| Programmer defines the logic | Algorithm estimates patterns from data |
| Useful when rules are clear | Useful when patterns are complex or difficult to specify |

ML does not remove programming. We still write code to collect, clean, prepare data, train models, evaluate them and use them.

## 3. Important terminology

- **Dataset:** Collection of examples used for analysis or learning.
- **Sample / observation / instance:** One row or example in a dataset.
- **Feature (X):** An input variable used by a model. Example: area, age or income.
- **Target / label (y):** The value the model is expected to predict.
- **Model:** A mathematical function or learned representation that maps inputs to outputs.
- **Algorithm:** The procedure used to learn the model from data.
- **Training:** The process of fitting a model to data.
- **Prediction / inference:** Using a trained model on new input data.
- **Parameters:** Values learned by the model during training, such as coefficients in linear regression.
- **Hyperparameters:** Settings chosen before or around training, such as tree depth or learning rate.

## 4. How an ML problem is framed

Example: predict house prices.

- Problem: estimate the sale price of a house.
- Features: area, bedrooms, location, age of property.
- Target: sale price.
- Learning type: supervised learning.
- Task: regression, because the target is a continuous numerical value.
- Evaluation: metrics such as MAE, MSE and R².

A model learns from historical examples. Its performance must be checked on data that was not used to fit it.

## 5. Where ML is used

- Recommendation systems
- Spam detection
- Fraud detection
- Demand and price prediction
- Image and speech recognition
- Customer churn prediction
- Medical image analysis (with appropriate clinical validation)

## 6. Limitations and risks

- Poor or biased data can produce poor or biased predictions.
- Models can overfit training data.
- Correlation does not automatically imply causation.
- Predictions can fail when real-world data changes (data drift).
- Some models are difficult to interpret.
- ML is not always necessary; a simple rule-based solution may be cheaper and more reliable.

## Key takeaway

ML learns patterns from examples, but a useful ML solution depends on correct problem framing, representative data, sound evaluation and ongoing monitoring—not merely choosing an algorithm.