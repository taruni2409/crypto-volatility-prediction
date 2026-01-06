Cryptocurrency Volatility Prediction using Price and Sentiment Data

Project Overview

This project investigates whether cryptocurrency market volatility can be predicted using a combination of historical price-based indicators and sentiment features derived from news and social media. The study compares traditional econometric models with modern machine learning and deep learning approaches to evaluate predictive accuracy, robustness, and interpretability.

The project is developed as part of a University of Hertfordshire MSc Data Science Final Project.

Research Question

Can cryptocurrency market volatility be accurately predicted using a combination of historical price-based indicators and sentiment data?

Dataset

The dataset contains daily observations for ten major cryptocurrencies, including:

Price-based features (returns, realised volatility, momentum)

Market activity indicators (volume-related features)

Sentiment scores derived from news and social media sources

Target variable: next-period realised volatility

The dataset was preprocessed to remove missing values, align time indices, and construct rolling volatility measures.

 Models Implemented

The following models are implemented and compared:

GARCH(1,1) – Econometric baseline for volatility clustering

RandomForest Regressor – Nonlinear ensemble model

XGBoost Regressor – Gradient-boosted tree model

LSTM – Deep learning model for sequential time-series patterns

All models are evaluated using a time-aware train–test split to avoid look-ahead bias.
