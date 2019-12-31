# **Linear Regression Model**
귀뚜라미는 시원한 날 보다 더운 날 더 자주 우는 것으로 알려져 있다고 합니다. 특정 온도에서 1 분당 귀뚜라미가 우는 횟수에 대한 데이터가 있다고 할 때 온도와 귀뚜라미가 우는 횟수에 대한 상관 관계를 학습하는 모델을 만들어 볼 것 입니다.

첫 번째로 할 것은 주어진 데이터를 그래프로 만들어 검토를 하는 것입니다. 데이터들을 펼쳤을때 데이터들 사이에 임의의 직선을 그어 눈에 띄게 멀리 떨어진 outsider들은 학습에 도움이 되지 않으니 미리 제거해 주는 것도 좋습니다.

![](https://developers.google.com/machine-learning/crash-course/images/CricketPoints.svg)

그래프를 보면 우는 횟수가 증가 할 수록 온도가 높은 온도임을 확인할 수 있습니다. 그리고 데이터들은 완전하지는 않지만 대충 하나의 일직선 상에 있는 것 같은 형태를 띄고 있습니다. 이는 현재 데이터가 선형 관계임을 나타냅니다. 이 관계를 근사로 하는 직선을 그으면 다음과 같은 형태가 됩니다.

![](https://developers.google.com/machine-learning/crash-course/images/CricketLine.svg)

직선이 모든 데이터를 정확하게 관통하지는 않습니다. 각 데이터들과 직선의 떨어져 있는 정도를 error 또는 loss로 보고 이를 최소화 하는 방향으로 직선을 그어 주면 하나의 선형 모델이 완성됩니다.
이는 수식으로 표현하면 다음과 같습니다.

![](https://blogfiles.pstatic.net/MjAxOTEyMzFfMjI2/MDAxNTc3Nzk3Nzk3MjA1.ZiGAHFjR709GLiz-adnfti7A26mkuEV73mo68TQYMJQg.q0jFN_ITAn5KguwvAndviFmobeNbKVS2Lf2KK1-ISqcg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG?type=w3)


where 
* Y is predicted label(target value)
* B0 is the bias
* Bj is weight of each features.
* Xj is the descriptive features.

보통 머신러닝에서는 B를 w로 나타기도하며, w0에 대한 fearture value는 편의상 1로 가정합니다.

x는 주어진 데이터들의 하나의 특성 값을 말하며 w는 그 특성 값들에 대한 가중치라고 생각하면 됩니다.
즉 하나의 인스턴스가 주어지면 여러개의 특성이 존재할 텐데 미리 주어진 가중치들을 곱하여 모두 더하면 그 인스턴스에 대한 예측값 Y가 나옵니다.

# **Training and Loss**

모델을 학습하는 것은 예측하고자 하는 값, 즉 라벨이 존재하는 여러 데이터들로부터 적당한 가중치와 bias를 결정하는 것입니다. 이를 학습이라하며 학습된 모델에 입력을 넣으면 출력인 예측 값이 나오는 것입니다.
항상 최선의 모델은 존재하지 않으며 최선의 가중치나 편향도 존재하지 않습니다. 다만 주어진 상황에서 가장 잘 들어 맞는 모델을 찾아 학습할 뿐 입니다.
Supervised Training에서 다양한 예를 검토해보고 loss(or error)를 최소화 하는 모델을 찾아내는 과정을  empirical risk minimization이라고 합니다.

loss는 모델을 통한 예측이 얼마나 잘못되었는지를 나타내는 수치이며 모델의 예측이 완벽한 경우 loss가 없다고 합니다. 

![](https://developers.google.com/machine-learning/crash-course/images/LossSideBySide.png)

위의 그림을 보면 왼쪽 그래프보다 오른쪽 그래프가 예측 모델인 파란선에서 데이터들이 더 가깝에 분포함을 알 수 있습니다. 이는 예측을 훨씬 잘 했다는 것을 나타냅니다.
이러한 loss(or error)는 사용자의 기호에 맞게 유의미한 손실 함수를 만들 수 있습니다.
예를 들어 거리를 손실의 수치로 사용한다거나, 거리를 사용하는 경우 제곱이 단위를 변화시켜 해석이 불편하다면 여기에 루트를 씌우거나 각 차원의 직선 거리의 절대 값들을 더하는 식 등 다양한 손실 함수가 존재합니다.

가장 간단하게 사용하는 손실 함수는 *L2 loss*이며 이는 단순하게 라벨의 값과 예측값의 차이를 제곱한 것입니다. 즉, 2차원 평면 상에서 거리를 나타냅니다.

다른 손실 함수로는 *MSE*가 존재합니다.

![](https://blogfiles.pstatic.net/MjAxOTEyMzFfMTk4/MDAxNTc3Nzk5MTQ1MTg0.q5RSeBTkuoEnXi3-Z6q14FrtdXwQkufZxDoy3VuFKL0g.0lNS_SwpaaCWQvNenS8bavp1jqDOU3WtKwf6sxG2OoAg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG?type=w3)

where
* (x,y) is an example, x is the set of features and y is the example's label
* prediction(x) is a function of the weights and bias
* D is a data set containing many labeled examples
* N is the number of examples in D

학습 모델과 마찬가지로 최적의 손실 함수(loss function)은 존재하지 않으며 사용자의 편의에 의해 적절한 손실 함수를 결정하면 됩니다.