# 22. Deep Learning based Vision(딥러닝 기반 비전) 4 - Fast R-CNN 학습과 FCN

## 0. 전체 흐름 먼저 보기

이번 강의는 영상에서 물체를 찾는 두 가지 방법을 다룬다.

| 방법 | 무엇을 하는가? |
| --- | --- |
| Fast R-CNN | 물체가 무엇인지와 어디에 있는지 사각형으로 검출 |
| FCN(Fully Convolutional Network, 완전 합성곱 신경망) | 영상의 각 픽셀이 어떤 클래스에 속하는지 분류 |

Fast R-CNN은 **물체의 사각형**, FCN은 **물체의 실제 영역**을 찾는 데 사용한다.

---

## 1. Fast R-CNN: 왜 빠를까?

![](22_vision_assets/rcnn_comparison.png)

R-CNN은 Selective Search(선택적 탐색)로 만든 약 2,000개 후보를 CNN에 각각 입력한다. 비슷한 후보끼리도 같은 계산을 여러 번 한다. CNN, SVM(서포트 벡터 머신), 상자 보정기를 따로 학습해야 한다는 단점도 있다.

Fast R-CNN은 **영상 전체를 CNN에 한 번 입력하여 만든 특징 맵을 모든 후보가 공유한다.** 분류와 위치 보정도 한 신경망에서 함께 학습한다.

### 1.1 작동 과정

![](22_vision_assets/fast_rcnn_architecture.png)

1. Selective Search로 약 2,000개 후보 영역을 만든다.
2. CNN으로 영상 전체의 Feature map(특징 맵)을 계산한다.
3. RoI Projection(관심 영역 투영)으로 후보가 특징 맵의 어디에 있는지 찾는다.
4. RoI Pooling(관심 영역 풀링)으로 후보마다 동일한 크기의 특징을 만든다.
5. FC(Fully Connected, 완전연결층)를 통과시켜 Softmax(클래스 확률)와 Bounding-box regression(경계 상자 보정) 결과를 얻는다.

물체 클래스가 $`K`$개이면 분류 출력은 $`K+1`$개(배경 포함), 상자 보정 출력은 $`4K`$개(클래스마다 중심 및 크기 보정값 4개)이다.

예: 물체가 20종류이면 분류 21개, 보정 $`4\times20=80`$개.

## 2. RoI Projection과 RoI Pooling

### 2.1 RoI Projection(관심 영역 투영)

![](22_vision_assets/roi_projection.png)

왼쪽 노란 상자는 원본 영상의 후보 영역이고, 오른쪽 파란 격자 전체는 CNN이 만든 특징 맵이다. 오른쪽 노란 상자는 원본 후보와 대응하는 특징 맵의 범위이다.

VGG16의 conv5까지 크기를 절반으로 줄이는 풀링을 4번 거치면 Total stride(전체 스트라이드)는 $`2^4=16`$이다.

- 왼쪽 위 좌표: $`(320,160)\rightarrow(320/16,160/16)=(20,10)`$
- 오른쪽 아래 좌표: $`(720,480)\rightarrow(720/16,480/16)=(45,30)`$

실제로는 특징 맵의 좌표를 정수로 반올림하면서 위치 오차가 생길 수 있다. RoIAlign(관심 영역 정렬)은 반올림 대신 보간을 사용해 이 문제를 줄인다.

### 2.2 RoI Pooling(관심 영역 풀링)

후보 영역마다 크기가 다르므로, 일정한 개수의 칸으로 나누고 각 칸의 최댓값을 구한다. 채널마다 따로 계산한다.

강의 그림의 숫자를 이용해 4×4 후보 영역을 2×2 출력으로 줄이는 예시를 만들었다. 같은 색의 2×2 칸마다 최댓값을 선택한다.

![](22_vision_assets/roi_pooling_corrected.png)

```math
\begin{bmatrix}
0&5&1&3\\
6&1&2&0\\
1&2&7&1\\
2&0&3&5
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
6&3\\
2&7
\end{bmatrix}
```

- 왼쪽 위: $`\max(0,5,6,1)=6`$
- 오른쪽 위: $`\max(1,3,2,0)=3`$
- 왼쪽 아래: $`\max(1,2,2,0)=2`$
- 오른쪽 아래: $`\max(7,1,3,5)=7`$

원본 Fast R-CNN의 VGG16은 후보마다 $`7\times7\times512`$로 만든다. 완전연결층에 전달할 값의 개수는 $`7\times7\times512=25,088`$개로 일정하다.

## 3. Fast R-CNN의 학습

ImageNet에서 사전 학습한 VGG16을 이용한다. 마지막 풀링을 RoI Pooling으로 바꾸고, 기존 1,000종류 분류층을 Softmax와 상자 보정 출력층으로 교체한다.

### 3.1 Bounding-box regression(경계 상자 보정)

![](22_vision_assets/bbox_regression.png)

노란 점선 상자 $`P`$는 후보, 초록 상자 $`G`$는 Ground truth(실제 정답)이다. 후보 상자를 정답에 가깝게 이동시키고 크기를 바꾸는 값 4개를 학습한다.

- $`v_x,v_y`$: 중심 이동 정도
- $`v_w,v_h`$: 너비·높이 변화 정도

```math
v_x=\frac{G_x-P_x}{P_w},\quad
v_y=\frac{G_y-P_y}{P_h}
```

```math
v_w=\ln\frac{G_w}{P_w},\quad
v_h=\ln\frac{G_h}{P_h}
```

예: 후보 중심 (50,40), 크기 (20,10), 정답 중심 (52,41), 크기 (24,12)라면:

- $`v_x=(52-50)/20=0.1`$
- $`v_y=(41-40)/10=0.1`$
- $`v_w=\ln(24/20)=\ln1.2\approx0.1823`$
- $`v_h=\ln(12/10)=\ln1.2\approx0.1823`$

### 3.2 Multi-task loss(다중 작업 손실)

분류와 위치 보정을 동시에 잘하도록 학습한다.

- Classification loss(분류 손실): 정답 클래스의 확률이 높아지도록 학습.
- Localization loss(위치 손실): 예측 상자가 정답과 가까워지도록 학습.

물체가 있는 후보는 두 손실을 더한다. 분류 손실은 정답 클래스의 확률이 높을수록 작아지고, 보정 손실은 네 보정값의 Smooth L1 손실을 더한 값이다. Background(배경) 후보에는 보정할 정답 물체가 없으므로 분류 손실만 사용한다.

### 3.3 Smooth L1 loss(부드러운 L1 손실)

![](22_vision_assets/smooth_l1.png)

오차가 작으면 제곱 오차처럼, 크면 절댓값 오차처럼 증가하는 손실 함수이다. 큰 오차가 학습을 지나치게 흔드는 것을 줄인다.

```math
\operatorname{smooth}_{L_1}(x)=
\begin{cases}
0.5x^2 & |x|<1\\
|x|-0.5 & |x|\geq1
\end{cases}
```

- 오차가 $`0.5`$이면: $`0.5\times0.5^2=0.125`$
- 오차가 $`-2`$이면: $`|-2|-0.5=1.5`$

$`x`$의 부호가 달라도 같은 크기의 오차에는 같은 손실을 준다.

## 4. Fast R-CNN의 검출 결과와 한계

검출할 때는 영상 크기 조절 → 후보 생성 → CNN과 RoI Pooling → 상자 보정 → NMS(비최대 억제) 순으로 진행한다.

| 구분 | R-CNN | Fast R-CNN |
| --- | ---: | ---: |
| 학습 시간 | 84시간 | 9.5시간 |
| 영상당 검출 시간(후보 생성 제외) | 47초 | 0.32초 |

원 논문의 VGG16 실험 기준이다. Fast R-CNN도 Selective Search에 약 2초(CPU)가 더 필요하다. 이 후보 생성이 새로운 Bottleneck(병목)이 된다.

Faster R-CNN은 RPN(Region Proposal Network, 영역 후보 신경망)을 이용해 후보 생성 속도를 높이고, Mask R-CNN은 RoIAlign으로 위치 정렬 정확도를 높인다.

---

## 5. FCN과 Semantic segmentation(의미적 영역 분할)

![](22_vision_assets/semantic_segmentation.png)

왼쪽 원본에서 오른쪽처럼 배경은 검은색, 사람은 연한 분홍색, 말은 진한 분홍색으로 나타낸다. **픽셀마다 물체 종류를 결정한 결과**이다.

| 방법 | 출력 |
| --- | --- |
| Image classification(영상 분류) | 영상 전체의 클래스 |
| Object detection(객체 검출) | 각 물체의 클래스와 경계 상자 |
| Semantic segmentation(의미적 영역 분할) | 모든 픽셀의 클래스 |

PASCAL VOC의 경우 물체 20종류와 배경 1종류를 합쳐 픽셀마다 21개의 클래스 점수를 예측한다. 가장 높은 점수의 클래스를 선택하면 $`H\times W`$ 크기의 Label map(클래스 지도)이 된다.

같은 종류의 사람이나 자동차가 여러 개 있더라도 Semantic segmentation은 같은 클래스 색으로 표시한다.

### 5.1 Receptive field(수용 영역)

![](22_vision_assets/receptive_field.png)

특징 맵의 값 하나를 계산할 때 영향받는 원본 영상의 범위이다. 합성곱층을 여러 번 거치면 더 넓은 영역의 정보를 이용한다.

그림에서 아래층은 커널 3, 스트라이드 2이고 위층은 커널 3, 스트라이드 1이다.

- 다음 위치는 원본에서 2칸 떨어져 있다.
- 첫 번째 위치가 원본 3칸을 보고, 나머지 위치 2개가 각각 2칸씩 더 넓어진다.
- 최종 수용 영역: $`3+(3-1)\times2=7`$칸

### 5.2 FCN은 왜 완전연결층을 바꿀까?

![](22_vision_assets/convolutionalization.png)

일반적인 분류 신경망은 특징을 펼쳐 완전연결층(FC)을 거치고, 영상 전체의 클래스 점수를 출력한다.

FCN은 완전연결층을 Convolution layer(합성곱층)로 바꾸어 **공간 위치별 클래스 점수**를 만든다. 따라서 다양한 크기의 영상을 입력할 수 있고 물체가 어디에 있는지도 알 수 있다.

- FC6 → 7×7 합성곱 (VGG16 예시)
- FC7 → 1×1 합성곱
- 마지막 1×1 합성곱 → 21개 클래스 점수 맵

학습할 때는 각 픽셀의 정답과 예측을 비교하는 Pixel-wise loss(픽셀별 손실)를 합산한다.

## 6. 작은 특징 맵을 원본 크기로 복구하기

### 6.1 Upsampling(업샘플링)

![](22_vision_assets/upsampling.png)

CNN에서 여러 번 다운샘플링하면 특징 맵의 가로·세로 크기가 작아진다. 픽셀 단위 분할을 하려면 작은 클래스 점수 맵을 원본 크기로 확대해야 한다.

- Transposed convolution(전치 합성곱, Deconvolution이라고도 부름): 작은 특징 맵을 큰 맵으로 변환하는 합성곱 연산이다. 원래 영상의 정확한 역연산은 아니다.
- Bilinear interpolation(이중선형 보간): 주변 4개 값과 거리를 이용해 중간 값을 계산하는 방법이다.

### 6.2 Skip architecture(건너뛰기 구조)

![](22_vision_assets/fcn_output.png)

작은 특징 맵을 단순히 크게 확대하면 경계가 흐릿해진다. 깊은 층은 물체의 종류를 잘 알지만 위치가 대략적이고, 얕은 층은 경계 등 세밀한 위치 정보를 더 많이 유지한다.

![](22_vision_assets/skip_architecture.png)

Skip connection(건너뛰기 연결)은 이렇게 다른 층의 정보를 결합해 세밀한 분할 결과를 만든다. 클래스별 점수 맵의 크기를 맞추고 더한 다음 원본 크기로 확대한다.

| 모델 | 이용하는 점수 맵 | 최종 확대 전 스트라이드 | mean IU |
| --- | --- | ---: | ---: |
| FCN-32s | 깊은 층 | 32 | 59.4% |
| FCN-16s | 깊은 층 + pool4 | 16 | 62.4% |
| FCN-8s | 깊은 층 + pool4 + pool3 | 8 | 62.7% |

같은 실험에서 FCN-8s가 더 세밀한 결과를 얻었다. 하지만 얇은 물체나 복잡한 경계는 여전히 정확히 분할하기 어려울 수 있다.

## 7. Segmentation metrics(영역 분할 평가 지표)

![](22_vision_assets/metrics.png)

Confusion matrix(혼동 행렬)는 정답과 예측 결과의 픽셀 개수를 정리한 표이다. **행은 정답, 열은 예측, 대각선은 정답과 예측이 일치한 픽셀 수**이다.

예: 전체 10픽셀을 배경과 물체 두 종류로 분류한 경우.

| 정답 ↓ / 예측 → | 배경 | 물체 | 합계 |
| --- | ---: | ---: | ---: |
| 배경 | 5 | 1 | 6 |
| 물체 | 1 | 3 | 4 |
| 합계 | 6 | 4 | 10 |

### 7.1 Pixel accuracy(픽셀 정확도)

전체 픽셀 중 정답을 맞힌 비율이다.

```math
\frac{5+3}{10}=0.8=80\%
```

### 7.2 Mean accuracy(평균 클래스 정확도)

클래스마다 정확도를 계산하고 평균낸다.

```math
\frac{5/6+3/4}{2}\approx0.7917=79.17\%
```

### 7.3 Mean IU / mIoU(평균 교집합 대 합집합 비율)

각 클래스의 IoU는 정답 영역과 예측 영역이 얼마나 겹치는지를 나타낸다.

배경 IoU:

```math
\frac{5}{6+6-5}=\frac57\approx0.7143
```

물체 IoU:

```math
\frac{3}{4+4-3}=\frac35=0.6
```

두 클래스의 IoU를 평균낸다.

```math
\mathrm{mIoU}=\frac{0.7143+0.6}{2}\approx65.71\%
```

### 7.4 Frequency-weighted IU(빈도 가중 IU)

픽셀 수가 많은 클래스에 더 큰 비중을 주어 IoU를 평균낸다.

```math
\frac6{10}\times\frac57+\frac4{10}\times\frac35
\approx66.86\%
```

---
