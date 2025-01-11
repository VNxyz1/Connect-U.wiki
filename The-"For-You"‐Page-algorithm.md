# Relevance Scoring and Recommendations

## Parameter Weights

### **Hosted or Participated Events**: 80%
- **Categories**: 40%
- **Tags**: 10%
- **Location**: 50%

### **Events Clicked (Detail Page Viewed)**: 20%
- **Categories**: 40%
- **Tags**: 10%
- **Location**: 50%

### **Friends attending or hosting the event**
If one or more friends are attending or hosting an event, this adds a multiplier of 10% to the relevance score.

## Rating Matrix

| Attribute   | Events Clicked | Hosted/Participated Events | 
|-------------|----------------|----------------------------|
| **Categories** | 8%             | 32%                        |
| **Tags**       | 2%             | 8%                         |
| **Location**   | 10%            | 40%                        |



## Relevance Score Formula

<br><br>

$$
\text{Relevance} = (c + hp) \cdot fb
$$

<br><br>

### **Definitions**
- **c**: Relevance from clicked events
- **hp**: Relevance from hosted or participated events
- **fb**: Bonus from friends attending the event


## Example array
![example image array 1](https://github.com/user-attachments/assets/3482cc45-4a58-4423-a7b7-a3d21ad1cdf8)
![example image array 2](https://github.com/user-attachments/assets/8103e79a-a1f7-4b8e-b713-e0d421ecf94e)


## Sources for Recommendation Algorithms
- [https://datasolut.com/wiki/recommender-engine/](https://datasolut.com/wiki/recommender-engine/)
- [https://en.wikipedia.org/wiki/Recommender_system/](https://en.wikipedia.org/wiki/Recommender_system)

---
### Notes
This document outlines the calculation of event relevance using weighted parameters and a formula-based approach, complemented by external resources for recommendation systems. 

On a related note, a Reddit user, **Haunting_Welder**, shared the following thought on the complexity of recommendation systems:

> "Netflix held a competition for an algorithm to improve theirs by 10%. They offered $1 million as a reward. Pretty sure every top contestant was researched by teams and involved several different recommendation systems combined. I believe the actual Netflix system has over 100 different algorithms. If you think you can come up with a better algorithm in a week or two, have at it."

This highlights the immense complexity behind top-tier recommendation systems and serves as a gentle reminder that even incremental improvements require significant effort and expertise.

