### 1. 기본 용어
- 텐서 : Tensorflow에서 다뤄지는 모든 데이터. 다차원 배열이나 벡터를 뜻함 
- 노드(= Operation) : 텐서를 받아 연산을 처리한 후 새로운 텐서를 내보내는 처리 단위
- 엣지 : 텐서들을 흘리는 경로(노드에 텐서를 입/출력)
- Session : 모든 Operation이 일어나는 실행 환경(Operation 실행기)
- Variables : 메모리 상에서 텐서를 저장하는 버퍼

### 2. 기본 동작원리

### 3. 자주쓰이는 함수들
tf.matmul : 
tf.placeholder() : 데이터의 형태만 미리 지정하고 실제 데이터는 runtime에 입력받도록 해주는 함수
```python
x = tf.placeholder("float32", [None, None])
y = tf.placeholder("float32", [None, None])
z = tf.matmul(x, y)
sess = tf.Session()

_x = np.ones((2,3))
_y = np.random.random_integers(-10.0, 10.0, (3, 2))

print sess.run(z, feed_dict = {x: _x, y : _y})
```

### 4. Gradient_descent 예제 코드
```python
#coding:utf-8 : 한국어 인코딩

import tensorflow as tf
import numpy as np

# 처음에 가지고 있는 데이터(없으니 생성)
W_data = [0.1, 0.2]  # weight(두 곳에서(2행) 입력이 들어가므로 edge가 2개가 되어야 함)
b_data = 0.3    # bias
x_data = np.float32(np.random.rand(2, 100))   # 2행 100열의 0~1사이 데이터 생성, float64 -> float32 변환
y_data = np.dot(W_data, x_data) + b_data    # Linear Hypothesis, 행렬의 곱셈(내적) => (1, 2) * (2, 100) = (1, 100)

# 학습시키고자 하는 값들(변수)
b = tf.Variable(tf.zeros([1]))  # b에 0이 들어감(bias를 0으로 초기화)
W = tf.Variable(tf.random_uniform([1, 2], -1.0, 1.0))   # weight는 -1~1까지의 1행 2열 배열

# Linear Hypothesis
y = tf.matmul(W, x_data) + b    # matmul은 Multiple matrix => 행렬의 곱셈(내적) : np.dot 과 동일

# 손실 함수 정의(loss function)
loss = tf.reduce_mean(tf.square(y - y_data))    # sqr error를 이용
lr = 0.5   # learning rate
# 경사하강법을 통한 손실함수 최소화 => 미분계산을 스스로 해줌
optimizer = tf.train.GradientDescentOptimizer(lr)   # optimizer는 경사하강법으로 설정
train = optimizer.minimize(loss)    # loss를 minimize 하게끔하는 train operation

# 실행(by Session)
# init = tf.initialize_all_variables()
init = tf.global_variables_initializer()   # 모든 변수 초기화
sess = tf.Session()     # Session은 tensorflow의 operation 실행기(실행 환경)
sess.run(init)

# 학습 진행
# python의 range(start = 0, stop, step = 1) : 일정 깐격의 list 생성 => 지정 범위가 넓을수록 메모리 할당이 많음
# python의 xrange : range와 똑같지만 list가 아니라 xrange 타입(수정 불가한 iteration 타입)으로 생성 => 지정한 크기에 상관 없이 memory 할당량이 일정
# 추가적으로, 자신이 속한 데이터값을 한번에 메모리에 로딩하는 것이 아니라 해당 값에 접근할 때 하나씩 로딩(generator의 yield와 동일한 방식)
# + list에서는 가능한 다양한 연산들(함수들) 사용 불가
for step in xrange(0, 201):     # 200번 학습
    sess.run(train)     # train operation을 실행
    if(step % 20 == 0):
        print step, sess.run(W), sess.run(b)    # 변수 W와 b값을 출력

# 데이터들을 넣어준 것만으로 데이티들 사이의 관계성을 파악하여 기존에 설정한 bias와 weight를 찾음
```

# 참고 : Tensorflow 시작하기(https://gist.github.com/haje01/202ac276bace4b25dd3f)