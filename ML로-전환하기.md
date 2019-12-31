**Linear Regression Model**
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
