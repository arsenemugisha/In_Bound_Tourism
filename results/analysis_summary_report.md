
# Tourism Destination Volatility Classification - Analysis Report

## Research Question
Can destinations be classified into low, medium, and high volatility groups based on their historical international tourist arrivals, and what factors best predict these volatility levels?

## Dataset Summary
- **Total destinations analyzed**: 147
- **Time period**: 1995-2021 (27 years)
- **Average data points per destination**: 23.4 years

## Volatility Classification
- **Low Volatility**: CV ≤ 0.307 (49 destinations)
- **Medium Volatility**: 0.307 < CV ≤ 0.474 (49 destinations)  
- **High Volatility**: CV > 0.474 (49 destinations)

## Model Performance
- **Best Model**: Logistic Regression
- **Test Accuracy**: 82.2%
- **Cross-Validation Accuracy**: 73.6% ± 7.2%

## Top Predictive Features
1. **range_to_mean_ratio** (Importance: 0.296)
2. **growth_std** (Importance: 0.133)
3. **growth_mean** (Importance: 0.110)

## Key Findings
- Tourism volatility can be effectively predicted using historical patterns
- Range-to-mean ratio is the strongest predictor of volatility class
- High volatility destinations are most accurately identified (94% precision)
- Growth characteristics and trend strength are important predictive factors

## Model Application
The trained model can classify new destinations into volatility categories using their historical tourism patterns, helping stakeholders make informed decisions about tourism investment and risk management.

Generated: 2025-12-10 11:19:19
