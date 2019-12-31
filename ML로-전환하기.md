**선형 회귀(linear regression)**
It has long been known that crickets (an insect species) chirp more frequently on hotter days than on cooler days. For decades, professional and amateur scientists have cataloged data on chirps-per-minute and temperature. As a birthday gift, your Aunt Ruth gives you her cricket database and asks you to learn a model to predict this relationship. Using this data, you want to explore this relationship.

First, examine your data by plotting it:

![](https://developers.google.com/machine-learning/crash-course/images/CricketPoints.svg)

**Figure 1. Chirps per Minute vs. Temperature in Celsius.**

As expected, the plot shows the temperature rising with the number of chirps. Is this relationship between chirps and temperature linear? Yes, you could draw a single straight line like the following to approximate this relationship:

![](https://developers.google.com/machine-learning/crash-course/images/CricketLine.svg)

**Figure 2. A linear relationship.**

True, the line doesn't pass through every dot, but the line does clearly show the relationship between chirps and temperature. Using the equation for a line, you could write down this relationship as follows:

_y = mx + b_

where:

 y is the temperature in Celsius—the value we're trying to predict.
 m is the slope of the line.
 x is the number of chirps per minute—the value of our input feature.
 b is the y-intercept.
By convention in machine learning, you'll write the equation for a model slightly differently:

_y` = b + w1x1_

where:

 y` is the predicted label (a desired output).
 b is the bias (the y-intercept), sometimes referred to as w0.
 w1 is the weight of feature 1. Weight is the same concept as the "slope"  in the traditional equation of a line.
 x1 is a feature (a known input).

To infer(predict) the temperature y` for a new chirps-per-minute value x1, just substitute the x1 value into this model.

Although this model uses only one feature, a more sophisticated model might rely on multiple features, each having a separate weight (w1, w2, etc.). For example, a model that relies on three features might look as follows:

_y` = w0 + ∑wi(dot_product)xi_

각 피쳐들마다 가중치들이 있고 그 가중치들을 각 피쳐에 곱한 값들을 더함으로써 모델링을 할 수 있다.
w0의 피쳐는 계산상 편의를 위해 항상 1로 가정한다.
초기에 가중치를 대충잡아 descent를 조절해 가며 모델을 수정할 수 있다.