# Sigmoid Function for ASI-ARCH Fitness Scoring

## Purpose
The sigmoid function amplifies small but significant performance gains while preventing reward hacking through over-optimization of single metrics.

## Mathematical Definition
```
σ(x) = 1 / (1 + e^(-10(x-0.5)))
```

Where:
- x = raw performance score (0 to 1)
- The factor 10 controls the steepness
- The offset 0.5 centers the sigmoid

## Characteristics
- Maps [0,1] → [0,1] non-linearly
- Steep gradient around x=0.5
- Amplifies differences in the middle range
- Saturates at extremes to prevent gaming

## Performance Mapping Examples
| Raw Score | Sigmoid Output | Amplification |
|-----------|----------------|---------------|
| 0.30      | 0.018          | Suppressed    |
| 0.40      | 0.119          | Suppressed    |
| 0.45      | 0.269          | Slight boost  |
| 0.50      | 0.500          | Neutral       |
| 0.55      | 0.731          | Amplified     |
| 0.60      | 0.881          | Amplified     |
| 0.70      | 0.982          | Saturated     |

## Implementation (Conceptual)
```python
import math

def sigmoid_transform(x):
    """Apply sigmoid transformation to amplify meaningful gains"""
    return 1 / (1 + math.exp(-10 * (x - 0.5)))

# Example usage in fitness calculation
raw_performance = 0.55  # 55% improvement
transformed = sigmoid_transform(raw_performance)  # 0.731 (73.1%)
```

## Why This Matters
1. **Rewards meaningful improvements**: A jump from 50% to 55% becomes 50% to 73%
2. **Ignores noise**: Small variations below 45% are suppressed
3. **Prevents gaming**: Can't achieve high scores through marginal gains
4. **Focuses exploration**: Encourages finding truly better architectures

## Usage in ASI-ARCH
The sigmoid is applied to the performance component of the composite fitness function:
```
Composite Fitness = σ(Performance) × 0.7 + LLM_Judge_Score × 0.3
```