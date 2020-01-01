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

## Pandas

### 기본 개념
pandas는 열 중심 데이터 분석 API입니다. 입력 데이터를 처리하고 분석하는데 효과적이며, 여러 머신러닝 프레임워크에서도 pandas 데이터 구조를 입력으로 지원합니다.

pandas의 기본 데이터 구조는 두 가지 클래스로 구현됩니다.
- DataFrame은 행 및 이름 지정된 열이 포함된 관계형 데이터 테이블이라 생각할 수 있습니다. 이는 데이터 조작에 일반적으로 사용하는 추상화입니다.
- Series는 하나의 열입니다. DataFrame에는 하나 이상의 Series와 각 Series의 이름이 포함됩니다.

Series를 만드는 한 가지 방법은 Series 객체를 만드는 것이며 DataFrame 객체는 String 열 이름과 매핑되는 'dict'를 각각의 Series에 전달하여 만들 수 있습니다. Series의 길이가 일치하지 않는 경우, 누락된 값은 NA/NaN 값으로 채워집니다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMjc5/MDAxNTc3ODYwOTE4ODM3._K1aE7Yo-CSdMlwIFRCDc2wQ5MlpMGN4zHQWKj3ppxcg.AMdSpbuZmQH8bENSKhoUP_0kfdGp5YWKr1QluRHVO2wg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

하지만 대부분의 경우 전체 파일을 DataFrame으로 로드합니다. 예로 캘리포니아 부동산 데이터가 있는 파일을 로드합니다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfNDQg/MDAxNTc3ODYxMDc5MDQ1.pgxe4MXj_oB9ovIWVezh7o7RyAmyHlFEOU04B4t8Fjsg.CXPDCn8_2hsGUkkJwX1KXxmlEWnK7YHxI_xN_O003Nkg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

DataFrame.describe() 대신 DataFrame.head()를 사용하는 경우 레코드 중 처음 몇개만 표시합니다.

Pandas의 또 하나의 강력한 기능은 그래프를 만드는 능력이며, 그 예로 hist('열 이름')의 경우 빠르게 한 열에서 값의 분포를 검토할 수 있습니다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMTU0/MDAxNTc3ODYxMjg3Mzcx.DE41tgR_qCvmJcYgHwEaEC0kDmkkHGwj8nb5dkHsaOMg.WuxmJUTvVtfGUP4pi5ktnMc8ujOAZ_aq5ldN0sH5Lo8g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

### Data Access

Python에서 사용한 dict/list 형식을 이용하여 DataFrame에 접근할 수 있습니다.
![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMTUw/MDAxNTc3ODYyNDEyMjI3._kEScpDfilblgoKOoqOrFGnf76Q2wUvPOOJ00Y4BJyYg.eEVguCw0P2-zM-KFwHSpaR9OGXiQMqpWVUGLNj2JQJ8g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

### Data Handling

기본적인 산술연산이 바로 Series에 적용 가능하며, Series는 Numpy 함수의 입력으로 대부분 사용가능 합니다. 또한 단일 열 변환에는 Series.apply를 사용하며 이는 lambda함수를 허용합니다.
마지막으로 DataFrame의 수정 역시 간단합니다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfNzYg/MDAxNTc3ODYzNDc0MTI1.vpMczs5GZ3FnVQwScosLm7U6_SabRiOFF_rIcsLtt4Qg.glY-DLC7eyzV9-Vw9LyYpHOLjF-XGa2SbC5WgS6pWe8g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)


***
실습 #1

다음 두 명제 모두 True인 경우에만 True인 새 부울 열을 추가하여 도시 테이블을 수정합니다.
- 도시 이름은 성인의 이름을 본따서 지었다.
- 도시 면적이 130제곱킬로미터보다 넓다.

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMzMg/MDAxNTc3ODYzODQ4Njk0.h7YzhpDYPSHvhyqXCveWD96eg7GxFg6cHiD6AG6Kz14g.6PPx0TqOSN0rojbaEYItgD5L3NcVYfGw1OaxoJ-V_A0g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

## 색인
Series와 DataFrame 객체 모두 각 행에 할당하는 index 속성을 정의합니다.
처음 객체 생성 시 색인 값이 자동으로 할당되며, 생성된 이후 색인 값은 고정됩니다. 이는 데이터 재정렬을 위한 것이며 재정렬을 하더라도 색인 값은 변하지 않습니다.(주민번호처럼 생각)

![](https://blogfiles.pstatic.net/MjAyMDAxMDFfNTUg/MDAxNTc3ODY0MjQ1NjYx.RzVM3GO1PY0TSv0qnNki37gz_Gz3uez9i65pJ6dgsDMg.hQr0lmLgkI85vuCJl6dPPs5IF4Mx36Qs-2DRCJxdB68g.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

reindex는 DataFrame을 섞기 위한 좋은 방법입니다(weka에서 randomize). 배열처럼 지정 된 색인을 random.permutation 함수에 전달하여 값을 섞은 후 재정렬을 하면 행 들을 쉽게 섞을 수 있습니다.


![](https://blogfiles.pstatic.net/MjAyMDAxMDFfMTQ3/MDAxNTc3ODY0NDE2Nzg5.6Dyvo8XdJuhWy5Lw7ofl_MGM4y2nGdVn3SKtYsh17scg.bE8Bjxq_85GhHWW7K0l6bQ16jU26Oxf1li34AmxuWiEg.PNG.sangwoo3179/%EC%BA%A1%EC%B2%98.PNG)

