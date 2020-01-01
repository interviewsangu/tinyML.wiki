# TensorFlow
TF는 머신러닝 모델을 빌드하기 위한 Computational framework입니다. 텐서플로우는 다양한 추상화 레벨에서 모델을 만들 수 있는 여러가지 다른 종류의 툴킷을 제공하고 있습니다.

![](https://developers.google.com/machine-learning/crash-course/images/TFHierarchy.svg)

텐서플로우는 다음 두 가지 요소로 구성됩니다.
- 그래프 프로토콜 버퍼
- 분산된 그래프를 실행하는 런타임 프로세스

어느 API를 사용하느냐는 상황에 따라 다릅니다. 추상화 수준이 높을수록 세부적인 내용을 알 필요 없이 간단하게 설계할 수 있지만 유연성이 많이 떨어집니다. 
일단은 최고 수준의 API로 시작하여 작업을 실행한 후 유연성이 필요한 경우 아래로 한 단계씩 이동하는게 합리적입니다.

## tf.estimator API
앞으로의 실습에서 대부분 해당 API를 사용합니다. 낮은 수준의 텐서플로우를 사용해도 되지만 높은 수준의 API를 사용하는 경우 코드의 크기를 크게 줄일 수 있습니다.

한 예로 tf.estimator로 구현된 Linear regression 프로그램의 형식은 다음과 같습니다.

`import tensorflow as tf`

`classifier = tf.estimator.LinearClassifier`
`classifier.train(input_fn=train_input_fn, steps=2000)`
`predictions = classifier.predict(input_fn=predict_input_fn)`

## Pandas 알아보기
https://colab.research.google.com/drive/1ze8tnhN-MWhmCzC7ZXBgLg732cpvWJBJ?hl=ko

## 텐서플로우 Linear Regression
https://colab.research.google.com/drive/1ENJCys7we50qLEnOkiX1QW7EbYlneu9y?hl=ko

## 합성 특성과 이상점의 효과
https://colab.research.google.com/drive/1hA3gmb1uWOvxSd3DqiNcfFNR6g8XppGW?hl=ko