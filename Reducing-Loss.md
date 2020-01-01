# How do we reduce loss?

![](https://developers.google.com/machine-learning/crash-course/images/GradientDescentDiagram.svg)

feedback을 통하여 newly updated된 parameter를 통해 Model을 수정하고 최적의 조건(손실이 변하지 않거나 매우 느리게 변할 때 까지)이 나올 때 까지 과정을 반복합니다.

- Hyperparametes는 모델이 학습되는 방식을 조절하는데 사용됩니다.
- loss function의 미분을 사용하여 가중치를 변경하는 방법을 사용합니다. 이는 Gradient Descent라고 불립니다.

예를 들어 L2 function이 2차원 곡선을 그릴 때 convex에서 기울기가 0인 지점을 찾아가면 손실이 최소화 되는 곳을 찾을 수 있습니다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfNjgg/MDAxNTc3ODU1MTk1OTc0.6LWwfjfJHmquTk-m_Aze54gZ4WgDcXDcYeVnXB8tIOkg.mzJSSTdAmSf86S6EAtTeKhS9XDExg1mZOrEmoTdek68g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG?type=w3)

Learning rate을 크게 하면 데이터가 크게 점프를 하고 rate을 작게 하면 loss가 감소하는 방향으로 조금씩(연산을 많이한다는 의미) 움직이게 됩니다.
- learning rate을 0.1로하고 첫 시작점에서 1 step씩 움직이면 총 81 steps를 소비합니다. 처음에는 이동 간격이 적당해 보이나 기울기가 0인 지점으로 갈 수록 이동 간격이 점차 작아지는 걸 확인할 수 있습니다. 이는 데이터 연산을 많이 한다는 의미입니다.
- learning rate을 1로 설정하면 단지 6 stpes만에 기울기가 0인 지점에 도달합니다.
- learning rate을 과도하게 크게 잡으면 기울기가 0인 지점을 쉽게 지나칠 수 있으며 기울기가 음인 구간과 양인 구간을 반복하여 크게 점프하기 때문에 적절한 learning rate를 설정 했을 때 보다 기울기가 0인 지점을 찾기 어렵게 됩니다.

    - NOTE : 실제 학습 상황에서 가장 최적의 learning rate은 존재하지 않습니다. 따라서 효과적으로 gradient descent가 converge할 수 있도록 적절한 크기의 rate을 설정하는게 중요하며 이는 과도하게 커서는 안될 것 입니다.
    - NOTE 2 : 실제 머신러닝 상황에서 단순히 위에 보이는 bowl 모양의 곡선이 존재하는 경우는 거의 없습니다. 대부분 logical minimum이 여러개 존재하며 global minimum을 찾기 위해서는 초기 값을 잘 설정해야 합니다.
    - NOTE 3 : 전체 데이터 셋을 사용하여 gradient를 계산하는 것은 낭비입니다. 놀랍게도 소규모 배치 또는 예가 하나 뿐인 배치에서 해당 알고리즘을 수행하는 것이 일반적으로 전체 데이터 셋을 이용하는 것보다 훨씬 효율적이라고 합니다. 수백만개의 데이터에서 기울기 하나를 찾는 것 보다 예시 하나에서 기울기를 찾는 것이 쉬운것은 당연한 것처럼..(ex - Mini-Batch Gradient Descent)


**실습 링크** - https://developers.google.com/machine-learning/crash-course/reducing-loss/playground-exercise

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMTUy/MDAxNTc3ODU2OTcwNDM0.VveuKRyMmOIkp9vPSfM1A8AjJz3UejKNdXf4Im4tm-8g.akFaZBWDmRtriQeolinXI6kUPIhZvTyEh50REuaAsfgg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

해당 실습에서는 Learning rate 0.1에서 효과적으로 수렴이 이루어집니다. 
학습률이 너무 높은 경우 가중치가 매우 크게 나타남을 확인할 수 있고 이는 계속적인 불안정성을 보여 경계 구분선이 계속적으로 변하는 결과로 나타납니다.
학습률이 매우 낮은 경우 수렴에 걸리는 시간이 매우 길어지기 때문에 속도가 너무 느려서 유용성이 사라집니다.