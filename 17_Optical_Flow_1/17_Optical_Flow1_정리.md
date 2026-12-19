# 17. Optical Flow(광류) 1 - Lucas–Kanade Method

## 0. 전체 흐름 먼저 보기

### 0.1 이번에 구하려는 값

Optical flow(광류)는 **연속된 두 영상에서 밝기 무늬가 어느 방향으로 얼마나 움직여 보이는지** 나타낸다. 한 점의 이동을 $`(u,v)`$로 쓰면 $`u`$는 가로 이동, $`v`$는 세로 이동이다.

![픽셀은 어디로 이동했는지 묻는 폭포 영상](17_optical_flow_assets/flow_question.png)

**그림 읽기:** 사진 한 장에서는 물이 어디 있는지 보인다. 다음 사진과 비교하면 물의 밝은 무늬가 어디로 이동했는지 추정할 수 있다. Optical flow가 찾는 것은 이 **영상 안의 무늬 이동**이다.

| 단계 | 하는 일 | 필요한 이유 |
|---|---|---|
| ① 두 프레임 준비 | 같은 장면의 이전·다음 영상을 비교한다. | 시간에 따른 변화를 본다. |
| ② 밝기 보존 가정 | 같은 점은 이동해도 밝기가 비슷하다고 둔다. | 두 위치가 같은 점인지 연결한다. |
| ③ 작은 이동으로 근사 | 밝기 변화를 미분값으로 표현한다. | 이동량에 대한 간단한 방정식을 만든다. |
| ④ 주변 픽셀 조건 모으기 | 작은 영역은 같은 $`(u,v)`$로 움직인다고 둔다. | 한 점만으로 부족한 식을 보충한다. |
| ⑤ Least squares(최소제곱) | 여러 식의 오차 합이 작아지는 이동을 구한다. | 측정 오차가 있어도 공통 이동을 추정한다. |
| ⑥ 해의 상태 확인 | 두 방향의 밝기 변화가 충분한지 본다. | 계산 가능한 점과 추적하기 좋은 점을 구분한다. |

> [!IMPORTANT]
> **먼저 기억하기**\
> **한 점: 식 1개, 미지수 2개 → 이동을 하나로 정하기 어렵다.**\
> **작은 영역: 같은 이동을 가정하고 여러 식을 모아 $`(u,v)`$를 구한다.**

### 0.2 수식을 읽는 최소한의 약속

| 기호                     | 영어(한국어)·뜻                                              |
| ---------------------- | ------------------------------------------------------ |
| $`I(x,y,t)`$             | Image intensity(영상 밝기): 시각 $`t`$의 위치 $`(x,y)`$에서 읽은 밝기     |
| $`I_0,I_1`$              | 이전 프레임과 다음 프레임의 밝기 함수                                  |
| $`u,v`$                  | Horizontal / vertical displacement(가로·세로 이동량)          |
| $`I_x,I_y`$              | Spatial derivatives(공간 미분): 가로·세로로 조금 움직일 때 밝기가 변하는 정도 |
| $`I_t`$                  | Temporal difference(시간 차이): 같은 위치에서 다음 밝기 − 이전 밝기      |
| $`\nabla I=(I_x,I_y)^T`$ | Image gradient(영상의 밝기 기울기 벡터)                          |
| $`\sum_i`$               | 모든 선택 픽셀 $`i`$의 값을 더한다.                                  |
| $`A^T`$                  | Transpose(전치): 행과 열을 바꾼다.                              |
| $`G^{-1}`$               | Inverse matrix(역행렬): $`G`$의 작용을 되돌리는 행렬                  |
| $`\|\mathbf e\|^2`$      | Squared norm(길이의 제곱): 각 성분을 제곱해 모두 더한 값                |
| $`\arg\min E`$           | 오차 $`E`$가 가장 작아지는 입력값을 고른다.                              |

**주의:** 이 단원에서 $`(u,v)`$는 **이동량**이다. 카메라 기하학에서 $`(u,v)`$를 **픽셀 위치**로 썼던 것과 구분한다. 또한 행렬 $`W`$는 Weight matrix(가중치 행렬)이다.

---

## 1. 영상과 움직임을 어떻게 표현할까?

### 1.1 Frame(프레임)과 시간

Video(동영상)는 시간 순서로 이어지는 Frame(프레임), 즉 영상 한 장들의 모음이다.

![공간 좌표와 시간으로 표현한 프레임 묶음](17_optical_flow_assets/space_time.png)

**그림 읽기:** 각 사각형이 한 프레임이다. $`x`$는 오른쪽, $`y`$는 아래쪽으로 증가하며, 뒤로 겹친 사각형들은 서로 다른 시각 $`t`$를 나타낸다. 노란 점의 밝기는 $`I(x,y,t)`$로 읽는다.

- $`(x,y)`$를 바꾸면 **같은 사진의 다른 위치**를 본다.
- $`t`$를 바꾸면 **다른 시각의 사진**을 본다.
- 같은 $`(x,y)`$의 밝기가 변했다고 해서 같은 물체점의 밝기가 변한 것은 아니다. 물체가 이동하여 그 자리를 다른 부분이 차지했을 수도 있다.

### 1.2 위치와 이동량의 차이

이전 프레임에서 점이 $`(x,y)`$에 있고, 다음 프레임에서 $`(x+u,y+v)`$에 있다면:

```math
\boxed{u=x_{\mathrm{next}}-x_{\mathrm{prev}},\qquad
v=y_{\mathrm{next}}-y_{\mathrm{prev}}}
```

**보충 계산 예시:** $`(10,20)\to(13,18)`$이면:

```math
u=13-10=3,\qquad v=18-20=-2.
```

따라서 오른쪽으로 3픽셀, 위로 2픽셀 이동했다. $`+y`$를 아래로 정했으므로 위쪽 이동의 $`v`$는 음수이다.

| 이동량 | 방향 |
|---|---|
| $`(u,v)=(2,0)`$ | 오른쪽으로 2픽셀 |
| $`(0,3)`$ | 아래로 3픽셀 |
| $`(-1,0)`$ | 왼쪽으로 1픽셀 |
| $`(0,-2)`$ | 위로 2픽셀 |

여기서는 프레임 간 시간 간격을 1로 두므로 $`(u,v)`$를 **한 프레임당 이동량**으로 계산한다. 실제 속도가 필요하면 이동량을 실제 시간 간격으로 나눈다.

### 1.3 Video hierarchy(동영상의 계층)

![동영상을 이야기 장면 샷 프레임으로 나눈 구조](17_optical_flow_assets/video_hierarchy.png)

| 단위 | 뜻 |
|---|---|
| Video(동영상) | 전체 영상 |
| Story(이야기) | 하나의 이야기 흐름 |
| Scene(장면) | 같은 상황·장소 등으로 묶은 부분 |
| Shot(샷) | 컷 전환 없이 이어지는 촬영 구간 |
| Frame(프레임) | 한 시각의 영상 한 장 |

**그림 읽기:** 위로 갈수록 큰 묶음, 아래로 갈수록 작은 구성 단위이다. Optical flow는 주로 연속 프레임 사이의 변화를 다룬다. 컷이 바뀌면 같은 점이 다음 프레임에도 있다는 가정이 깨질 수 있다.

---

## 2. Optical flow의 의미와 활용

### 2.1 Motion field(운동장)와 Optical flow(광류)

![실제 공간의 움직임을 영상면에 투영하는 관계](17_optical_flow_assets/motion_projection.png)

**그림 읽기:** 공간의 점과 카메라 중심을 잇는 선이 영상면을 만나는 위치가 영상점이다. 공간점이 이동하면 영상점도 움직인다. 이 **실제 3차원 운동이 영상에 투영되어 만드는 이동**이 Motion field(운동장)이다.

반면 Optical flow(광류)는 **영상에서 관찰한 밝기 패턴의 겉보기 이동**을 추정한 것이다. 조명 변화, 가림, 반복 무늬 등이 있으면 실제 점의 투영 이동과 다르게 추정될 수 있다.

### 2.2 Barber-pole illusion(이발소 기둥 착시)

![기둥의 실제 회전과 세로로 움직여 보이는 줄무늬](17_optical_flow_assets/barber_pole.png)

**그림 읽기:** 가운데 Real motion(실제 운동)은 기둥 표면이 회전하면서 옆으로 이동하는 모습이다. 오른쪽 Optical flow(광류)의 위쪽 화살표는 대각선 줄무늬가 위로 올라가는 것처럼 보이는 움직임이다.

같은 줄무늬의 어느 부분이 이동했는지 좁은 범위만 보고는 구별하기 어렵다. 그래서 **보이는 무늬의 이동 방향과 실제 표면의 이동 방향이 다를 수 있다.** 이 모호함은 뒤의 Aperture problem(조리개 문제)과 연결된다.

### 2.3 움직임 정보는 어디에 쓸까?

| Shot boundary detection(샷 경계 검출) | Background subtraction(배경 차분) |
|---|---|
| ![동영상의 컷 전환 경계](17_optical_flow_assets/shot_boundary.png) | ![고정 카메라 영상과 움직이는 물체 마스크](17_optical_flow_assets/background_subtraction.png) |
| 연속 영상의 내용이 크게 달라지는 지점을 찾아 샷을 나눈다. 화살표는 장면 전환 위치를 가리킨다. | 고정된 배경과 다른 부분을 찾아 움직이는 사람·물체를 분리한다. 오른쪽 흰 영역은 추출된 전경이다. |

| Motion segmentation(움직임 기반 영역 분할) | Motion stabilization(영상 흔들림 안정화) |
|---|---|
| ![함께 움직이는 물체를 색으로 나눈 영상](17_optical_flow_assets/motion_segmentation.png) | ![입력 영상의 불규칙한 흔들림을 완화하는 과정](17_optical_flow_assets/stabilization.png) |
| 비슷한 움직임을 보이는 픽셀들을 같은 물체 후보로 묶는다. 색은 실제 물체색이 아니라 분할된 영역 표시이다. | 프레임 간 카메라 움직임을 추정해 불필요한 흔들림을 보정한다. |

이 밖에도 Structure estimation(3차원 구조 추정), Dynamical model learning(시간에 따른 변화 모델 학습), Activity recognition(행동 인식)에 움직임을 활용한다. 위의 모든 응용이 반드시 같은 광류 알고리즘만 사용한다는 뜻은 아니다.

### 2.4 Dense(조밀한) 방법과 Sparse(성긴) 방법

| 구분 | Dense / direct methods(조밀한·직접 방법) | Feature-based methods(특징 기반 방법) |
|---|---|---|
| 어디에서 계산하나? | 많은 픽셀 또는 거의 모든 픽셀 | 코너·텍스처 등 선택한 특징점 |
| 결과 | 촘촘한 이동 벡터장 | 선택한 점들의 이동 벡터 |
| 주요 장점 | 물체·영역 전체의 움직임을 자세히 볼 수 있다. | 식별하기 좋은 점을 골라 추적한다. |
| 주요 주의점 | 밝기·외관 변화에 민감할 수 있다. | 특징이 없는 영역의 이동은 직접 얻지 못한다. |

Lucas–Kanade(루카스–카나데)의 핵심은 **작은 영역에서 같은 이동을 가정하는 계산**이다. 특징점 주변에 적용하면 Sparse tracking(성긴 특징점 추적)에 사용할 수 있다.

---

## 3. Brightness constraint(밝기 제약식)는 왜 나올까?

### 3.1 첫 번째 가정: Brightness constancy(밝기 보존)

![두 시각에서 점들의 위치를 연결한 모습](17_optical_flow_assets/two_frames.png)

**그림 읽기:** 왼쪽은 이전 프레임, 오른쪽은 다음 프레임이다. 같은 색의 작은 네모가 같은 점을 나타내며, 오른쪽 점선 네모는 이전 위치를 비교하기 위한 표시이다. 이동은 각 점의 이전 위치와 다음 위치의 차이이다.

같은 점이 $`(x,y)`$에서 $`(x+u,y+v)`$로 이동해도 밝기는 거의 같다고 가정한다.

```math
\boxed{I(x,y,t)=I(x+u,y+v,t+1)}
```

이전·다음 영상을 $`I_0,I_1`$로 줄여 쓰면:

```math
I_0(x,y)=I_1(x+u,y+v).
```

**같은 위치의 밝기를 같다고 두는 것이 아니다. 같은 점을 따라 이동한 위치의 밝기가 같다고 두는 것이다.**

예를 들어 이전의 $`(10,20)`$에서 밝기가 100이고 점이 오른쪽으로 2픽셀 이동했다면, 비교할 다음 밝기는 $`I_1(12,20)`$이다. $`I_1(10,20)`$과 같아야 하는 것은 아니다.

조명 변화, 그림자, 반사, Occlusion(가림)이 있으면 밝기 보존이 잘 맞지 않을 수 있다.

### 3.2 두 번째 가정: Small motion(작은 이동)

점이 조금만 움직이면 주변 밝기 변화를 **현재의 밝기 + 가로 변화량 + 세로 변화량**으로 근사할 수 있다.

```math
\boxed{I_1(x+u,y+v)\approx I_1(x,y)+I_xu+I_yv}
```

이것이 First-order Taylor approximation(1차 테일러 근사)이다. 이 식에서는 $`I_x,I_y`$를 다음 영상 $`I_1`$의 $`(x,y)`$ 부근에서 계산한 공간 미분값으로 사용한다.

| 항 | 쉬운 의미 |
|---|---|
| $`I_1(x,y)`$ | 이동 전 위치를 다음 영상에서 읽은 기본 밝기 |
| $`I_xu`$ | 가로 이동 $`u`$ 때문에 생길 밝기 변화의 근삿값 |
| $`I_yv`$ | 세로 이동 $`v`$ 때문에 생길 밝기 변화의 근삿값 |

예를 들어 $`I_x=3`$이면 가로로 1픽셀 움직일 때 밝기가 약 3만큼 증가한다는 뜻이다. $`u=2`$이면 가로 이동에 의한 변화는 약 $`3\times2=6`$이다. **단, 이 근사가 맞는 작은 범위에서 해석해야 한다.**

### 3.3 편미분은 어떻게 읽을까?

Partial derivative(편미분)는 다른 변수를 그대로 두고 한 방향의 변화만 보는 것이다.

```math
I_x=\frac{\partial I}{\partial x},\qquad I_y=\frac{\partial I}{\partial y}.
```

이산 영상에서는 이웃 픽셀의 밝기 차이로 이를 근사할 수 있다. 원리를 보기 위한 한 가지 예는:

```math
I_x\approx I_1(x+1,y)-I_1(x,y),
```

```math
I_y\approx I_1(x,y+1)-I_1(x,y).
```

실제 미분 필터·차분 방식에 따라 값의 배율과 근사 위치는 달라질 수 있다. 계산 문제에서 미분값을 주면 주어진 값을 그대로 사용한다.

시간 차이는 **같은 픽셀 위치**에서 계산한다.

```math
\boxed{I_t=I_1(x,y)-I_0(x,y)}
```

예를 들어 같은 위치의 이전 밝기가 100, 다음 밝기가 94이면 $`I_t=94-100=-6`$이다. 물체를 따라간 밝기 차이와 고정 위치에서의 시간 차이를 구분한다.

### 3.4 두 가정을 합쳐 밝기 제약식 유도하기

① 밝기 보존식에서 왼쪽을 오른쪽으로 옮긴다.

```math
0=I_1(x+u,y+v)-I_0(x,y).
```

② 이동한 위치의 밝기를 1차 근사로 바꾼다.

```math
0\approx I_1(x,y)+I_xu+I_yv-I_0(x,y).
```

③ 같은 위치의 시간 차이를 묶는다.

```math
0\approx\underbrace{[I_1(x,y)-I_0(x,y)]}_{I_t}+I_xu+I_yv.
```

④ 근사한 모델 안에서 다음 선형식을 얻는다.

```math
\boxed{I_xu+I_yv+I_t=0}
```

이것을 Optical flow constraint equation(광류 제약 방정식), 또는 Brightness constraint(밝기 제약식)라고 한다.

```math
\boxed{I_xu+I_yv=-I_t}
```

**가로·세로 이동으로 설명되는 밝기 변화가, 고정 위치에서 관찰한 시간 변화와 상쇄되도록 이동량을 찾는 식**이다.

### 3.5 숫자로 확인하기

**보충 계산 예시:** $`I_x=2`$, $`I_y=1`$, $`I_t=-5`$이면:

```math
2u+v-5=0\quad\Rightarrow\quad 2u+v=5.
```

| 후보 이동 $`(u,v)`$ | 대입 결과 | 식 만족 여부 |
|---|---|---|
| $`(0,5)`$ | $`2(0)+5=5`$ | 만족 |
| $`(1,3)`$ | $`2(1)+3=5`$ | 만족 |
| $`(2,1)`$ | $`2(2)+1=5`$ | 만족 |

식이 하나라고 이동이 하나로 정해지지 않는다. 이것이 다음 문제로 이어진다.

---

## 4. Aperture problem(조리개 문제)과 Normal flow(법선 방향 광류)

### 4.1 왜 한 점으로는 이동을 정하기 어려울까?

```math
I_xu+I_yv=-I_t
```

아는 값은 $`I_x,I_y,I_t`$, 모르는 값은 $`u,v`$이다. **식은 하나, 미지수는 두 개**이므로 가능한 이동이 여러 개이다.

![좁은 창에서 본 선과 이동량 평면의 제약 직선](17_optical_flow_assets/aperture_graph.png)

**왼쪽 원형 그림:** 작은 창인 Aperture(조리개)를 통해 긴 경계선의 일부만 본다. 경계를 가로지르는 이동은 보이지만, 경계선을 따라 미끄러지는 이동은 같은 무늬처럼 보여 구분하기 어렵다.

**가운데 그래프:** 가로축은 영상 위치 $`x`$가 아니라 **가로 이동량 $`u`$**, 세로축은 영상 위치 $`y`$가 아니라 <strong>세로 이동량 $`v`$</strong>이다.

- 빨간 직선: 한 픽셀의 밝기 제약을 만족하는 모든 $`(u,v)`$.
- 원점: 이동량 $`(0,0)`$.
- 초록 화살표: 빨간 직선 위의 점 중 원점에서 가장 가까운 점으로 향하는 이동 벡터.
- 직각 표시: 가장 짧은 화살표는 제약 직선에 수직이다.

**경계선이 놓인 실제 영상과, 가능한 이동을 그린 $`(u,v)`$ 그래프는 서로 다른 공간**이다.

### 4.2 Normal flow는 무엇일까?

Image gradient(밝기 기울기) $`\nabla I=(I_x,I_y)^T`$는 밝기가 가장 빨리 증가하는 방향이고, Edge tangent(경계선을 따라가는 접선)에 수직이다.

Normal flow(법선 방향 광류)는 제약을 만족하는 이동 중 **길이가 가장 짧은 이동**이다. 밝기 기울기와 평행한 방향에 놓이며, 부호에 따라 기울기의 반대쪽을 향할 수도 있다.

```math
\boxed{\mathbf d_n=-\frac{I_t}{I_x^2+I_y^2}\begin{bmatrix}I_x\\I_y\end{bmatrix}}
```

$`\mathbf d_n`$은 한 점의 밝기 변화로 알아낼 수 있는 법선 성분이다. 실제 전체 이동 $`(u,v)^T`$와 항상 같지는 않다.

### 4.3 Normal flow 공식이 나오는 과정

먼저 $`\nabla I\ne\mathbf0`$인 경우를 생각한다. 가장 짧은 해는 기울기와 평행하므로 어떤 숫자 $`\alpha`$를 사용해:

```math
\mathbf d_n=\alpha\nabla I,\qquad u_n=\alpha I_x,\quad v_n=\alpha I_y
```

로 쓴다. 이를 밝기 제약식에 넣는다.

```math
I_x(\alpha I_x)+I_y(\alpha I_y)=-I_t
```

```math
\alpha I_x^2+\alpha I_y^2=-I_t
```

```math
\alpha(I_x^2+I_y^2)=-I_t\quad\Rightarrow\quad
\alpha=-\frac{I_t}{I_x^2+I_y^2}.
```

이 값을 $`\mathbf d_n=\alpha\nabla I`$에 넣으면 위의 공식이 된다.

```math
\mathbf d_n=-\frac{I_t\nabla I}{\|\nabla I\|^2}
```

**왜 가장 짧을까?** 같은 제약을 만족하는 다른 이동에는 경계선을 따라가는 성분 $`\mathbf d_{\parallel}`$을 추가할 수 있다. 이 성분은 기울기에 수직이므로 밝기 제약을 바꾸지 않는다.

```math
\mathbf d=\mathbf d_n+\mathbf d_{\parallel},\qquad
(\nabla I)^T\mathbf d_{\parallel}=0.
```

서로 수직인 두 성분의 길이 제곱은 더해지므로:

```math
\|\mathbf d\|^2=\|\mathbf d_n\|^2+\|\mathbf d_{\parallel}\|^2
\ge\|\mathbf d_n\|^2.
```

따라서 접선 성분을 0으로 둔 $`\mathbf d_n`$이 가장 짧다. **접선 성분이 실제로 0이라는 증명이 아니라, 한 점만으로는 그 성분을 알 수 없다는 뜻**이다.

### 4.4 Normal flow 계산 예시

앞의 $`I_x=2`$, $`I_y=1`$, $`I_t=-5`$를 사용한다.

```math
I_x^2+I_y^2=2^2+1^2=5
```

```math
\mathbf d_n=-\frac{-5}{5}\begin{bmatrix}2\\1\end{bmatrix}
=\boxed{\begin{bmatrix}2\\1\end{bmatrix}}.
```

확인하면 $`2(2)+1(1)-5=0`$이다. 그런데 $`(1,3)`$도 이 제약을 만족한다. 그 길이를 비교하면:

```math
\|\mathbf d_n\|=\sqrt{2^2+1^2}=\sqrt5,\qquad
\|(1,3)^T\|=\sqrt{1^2+3^2}=\sqrt{10}.
```

법선 해가 더 짧지만, 실제 이동이 무엇인지는 추가 정보가 있어야 판단한다. $`I_x=I_y=0`$이면 분모가 0이므로 이 공식으로 법선 이동을 계산할 수 없다.

---

## 5. Lucas–Kanade method(루카스–카나데 방법)

### 5.1 세 번째 가정: 작은 영역은 같은 이동

Local constant flow(국소적으로 일정한 광류)를 가정한다. 즉 작은 Window / patch(창·작은 영역) 안의 점들은 **비슷한 이동 $`(u,v)`$를 공유한다**고 둔다.

이 가정은 밝기 보존·작은 이동 가정에 **추가**하는 것이다. 주변 점의 밝기나 미분값이 같다는 뜻은 아니다.

```math
\begin{aligned}
I_x(p_1)u+I_y(p_1)v&=-I_t(p_1),\\
I_x(p_2)u+I_y(p_2)v&=-I_t(p_2),\\
I_x(p_3)u+I_y(p_3)v&=-I_t(p_3).
\end{aligned}
```

점마다 계수는 다르지만 **구하려는 $`u,v`$는 같다.** 픽셀마다 별도의 $`(u_i,v_i)`$를 미지수로 두면 부족한 식 문제가 그대로 남는다.

### 5.2 여러 직선의 교점으로 읽기

![여러 픽셀의 제약 직선이 공통 이동 부근에 모이는 모습](17_optical_flow_assets/lk_constraints.png)

**왼쪽 두 영상:** 작은 빨간 영역이 다음 프레임에서 이동한다. 그 안의 여러 점이 같은 이동을 한다고 가정한다.

**가운데 그래프:** 각 직선은 서로 다른 픽셀의 밝기 제약이다. 여러 직선이 만나는 위치 $`(u,v)`$가 공통 이동이다. 예를 들어 가로·세로 변화 방향이 서로 다른 점들의 식을 모으면 두 이동 성분을 함께 구할 수 있다.

실제 영상에서는 잡음과 근사 오차 때문에 직선들이 한 점에서 정확히 만나지 않을 수 있다. 그래서 **모든 식에 대입했을 때 남는 오차의 제곱 합**을 최소화한다.

### 5.3 행렬 $`A\mathbf d=\mathbf b`$ 만들기

픽셀을 $`N`$개 선택하고, 이동 벡터를 $`\mathbf d=(u,v)^T`$로 둔다.

```math
\underbrace{\begin{bmatrix}
I_x(p_1)&I_y(p_1)\\
I_x(p_2)&I_y(p_2)\\
\vdots&\vdots\\
I_x(p_N)&I_y(p_N)
\end{bmatrix}}_{A}
\underbrace{\begin{bmatrix}u\\v\end{bmatrix}}_{\mathbf d}
=\underbrace{-\begin{bmatrix}I_t(p_1)\\I_t(p_2)\\\vdots\\I_t(p_N)\end{bmatrix}}_{\mathbf b}.
```

| 기호 | 크기 | 담은 값 |
|---|---|---|
| $`A`$ | $`N\times2`$ | 각 픽셀의 가로·세로 미분값 |
| $`\mathbf d`$ | $`2\times1`$ | 공통 이동량 $`u,v`$ |
| $`\mathbf b`$ | $`N\times1`$ | 각 픽셀의 $`-I_t`$ |

$`5\times5`$ 창이면 픽셀은 25개이므로 $`A`$는 $`25\times2`$이다. **창의 가로·세로 크기가 $`A`$의 행·열 크기와 같은 것은 아니다.**

### 5.4 Gray(명암 영상)와 RGB(컬러 영상)

![명암 영상과 RGB 영상의 방정식 구성](17_optical_flow_assets/gray_rgb.png)

명암 영상은 한 픽셀에 밝기 하나가 있으므로 한 식을 만든다. RGB 영상은 같은 픽셀에서 Red(빨강), Green(초록), Blue(파랑) 채널마다 식을 만들 수 있다.

```math
I_x^{(r)}u+I_y^{(r)}v=-I_t^{(r)},\quad
I_x^{(g)}u+I_y^{(g)}v=-I_t^{(g)},\quad
I_x^{(b)}u+I_y^{(b)}v=-I_t^{(b)}.
```

| 창 | 식의 개수 | $`A`$ 크기 | 미지수 수 |
|---|---:|---|---:|
| 명암 $`5\times5`$ | 25 | $`25\times2`$ | 2 |
| RGB $`5\times5`$ | $`25\times3=75`$ | $`75\times2`$ | 2 |

**색마다 이동을 따로 구하는 것이 아니라, 같은 물체점의 공통 이동을 여러 채널로 관찰하는 것**이다. 식이 늘어도 모두 비슷한 방향 정보만 주면 두 이동 성분이 충분히 정해지지 않을 수 있다.

---

## 6. Least squares(최소제곱): 공식 유도부터 계산까지

### 6.1 오차를 왜 제곱해서 더할까?

픽셀 $`i`$의 Residual(식에 남는 오차)을:

```math
e_i=I_x(p_i)u+I_y(p_i)v+I_t(p_i)
```

로 둔다. 정확히 맞으면 $`e_i=0`$이다. 전체 오차는:

```math
\boxed{E(u,v)=\sum_{i=1}^{N}e_i^2=\|A\mathbf d-\mathbf b\|^2}.
```

예를 들어 두 오차가 $`+2,-2`$이면 단순 합은 0이지만 제곱 합은 $`4+4=8`$이다. 제곱하면 서로 반대인 오차가 상쇄되지 않는다.

```math
\mathbf d^*=\arg\min_{\mathbf d}E(\mathbf d)
```

$`\mathbf d^*`$는 최소 오차의 숫자 자체가 아니라 **오차를 가장 작게 만드는 이동 벡터**이다.

### 6.2 $`u,v`$에 대해 미분해서 식 두 개 만들기

행렬 미분을 외우기 전에 성분별로 전개한다. $`a_i=I_x(p_i)`$, $`c_i=I_y(p_i)`$, $`b_i=-I_t(p_i)`$라 쓰면:

```math
E(u,v)=\sum_i(a_iu+c_iv-b_i)^2.
```

**① $`u`$로 미분한다.** 괄호 제곱의 미분은 $`2\times`$괄호$`\times`$괄호 안의 미분이다.

```math
\frac{\partial}{\partial u}(a_iu+c_iv-b_i)=a_i
```

```math
\frac{\partial E}{\partial u}=2\sum_i a_i(a_iu+c_iv-b_i)=0.
```

2로 나누고 괄호를 풀면:

```math
\sum_i a_i^2u+\sum_i a_ic_iv-\sum_i a_ib_i=0
```

```math
\left(\sum_i a_i^2\right)u+\left(\sum_i a_ic_i\right)v=\sum_i a_ib_i.
```

**② $`v`$로 미분한다.**

```math
\frac{\partial}{\partial v}(a_iu+c_iv-b_i)=c_i
```

```math
\frac{\partial E}{\partial v}=2\sum_i c_i(a_iu+c_iv-b_i)=0
```

```math
\left(\sum_i a_ic_i\right)u+\left(\sum_i c_i^2\right)v=\sum_i c_ib_i.
```

**③ 두 식을 행렬로 묶고 원래 미분 기호로 되돌린다.**

```math
\boxed{
\begin{bmatrix}
\sum_i I_x^2&\sum_i I_xI_y\\
\sum_i I_xI_y&\sum_i I_y^2
\end{bmatrix}
\begin{bmatrix}u\\v\end{bmatrix}
=-\begin{bmatrix}\sum_i I_xI_t\\\sum_i I_yI_t\end{bmatrix}}
```

여기서 모든 합은 같은 창 안의 픽셀들에 대해 계산한다. 이것이 Normal equations(정규방정식)이다.

### 6.3 왜 $`A^TA`$, $`A^T\mathbf b`$가 나올까?

세 픽셀만 적으면:

```math
A=\begin{bmatrix}a_1&c_1\\a_2&c_2\\a_3&c_3\end{bmatrix},\qquad
A^T=\begin{bmatrix}a_1&a_2&a_3\\c_1&c_2&c_3\end{bmatrix}.
```

첫 행과 첫 열을 곱하면 $`a_1^2+a_2^2+a_3^2`$, 첫 행과 둘째 열은 $`a_1c_1+a_2c_2+a_3c_3`$이다.

```math
A^TA=\begin{bmatrix}\sum_i a_i^2&\sum_i a_ic_i\\\sum_i a_ic_i&\sum_i c_i^2\end{bmatrix},
\qquad A^T\mathbf b=\begin{bmatrix}\sum_i a_ib_i\\\sum_i c_ib_i\end{bmatrix}.
```

따라서 6.2에서 미분해 얻은 식은 다음과 같다.

```math
\boxed{A^TA\mathbf d=A^T\mathbf b}
```

$`G=A^TA`$가 Invertible(역행렬이 존재)하면 양변 왼쪽에 $`G^{-1}`$을 곱한다.

```math
G^{-1}G\mathbf d=G^{-1}A^T\mathbf b\quad\Rightarrow\quad
\boxed{\mathbf d=(A^TA)^{-1}A^T\mathbf b}.
```

$`G`$가 $`2\times2`$인 이유는 **이동 미지수가 $`u,v`$ 두 개**이기 때문이다. 창이 $`5\times5`$여도 최종 정규방정식은 $`2\times2`$이다.

### 6.4 행렬 미분으로 같은 결과 확인하기

```math
E=(A\mathbf d-\mathbf b)^T(A\mathbf d-\mathbf b)
```

```math
=\mathbf d^TA^TA\mathbf d-\mathbf d^TA^T\mathbf b
-\mathbf b^TA\mathbf d+\mathbf b^T\mathbf b.
```

가운데 두 항은 서로 전치 관계인 스칼라이므로 값이 같다. $`G=A^TA`$, $`\mathbf h=A^T\mathbf b`$로 쓰면:

```math
E=\mathbf d^TG\mathbf d-2\mathbf d^T\mathbf h+\mathbf b^T\mathbf b.
```

```math
\frac{\partial E}{\partial\mathbf d}=(G+G^T)\mathbf d-2\mathbf h.
```

$`G`$는 대칭 행렬이므로 $`G^T=G`$이다. 상수 $`\mathbf b^T\mathbf b`$의 미분은 0이다.

```math
2G\mathbf d-2\mathbf h=0\quad\Rightarrow\quad G\mathbf d=\mathbf h.
```

이 식은 6.2에서 $`u,v`$를 각각 미분한 결과와 같다. 여기서 $`\mathbf h`$는 오른쪽 항의 벡터를 잠깐 줄여 쓴 기호이며, Homography(호모그래피)를 뜻하지 않는다.

### 6.5 시험 계산: 세 픽셀에서 $`(u,v)`$ 끝까지 구하기

**보충 계산 예시:** 한 창의 미분값이 다음과 같다고 하자.

| 픽셀 | $`I_x`$ | $`I_y`$ | $`I_t`$ | 밝기 제약 |
|---|---:|---:|---:|---|
| $`p_1`$ | 1 | 0 | -2 | $`u=2`$ |
| $`p_2`$ | 0 | 1 | -1 | $`v=1`$ |
| $`p_3`$ | 1 | 1 | -4 | $`u+v=4`$ |

앞 두 식이면 $`u+v=3`$인데 셋째 식은 4를 요구한다. 셋을 동시에 정확히 맞출 수 없으므로 최소제곱을 사용한다.

**① $`A,\mathbf b`$ 작성**

```math
A=\begin{bmatrix}1&0\\0&1\\1&1\end{bmatrix},\qquad
\mathbf b=-\begin{bmatrix}-2\\-1\\-4\end{bmatrix}
=\begin{bmatrix}2\\1\\4\end{bmatrix}.
```

**② 합 다섯 개 계산**

```math
\sum I_x^2=1^2+0^2+1^2=2,\qquad
\sum I_y^2=0^2+1^2+1^2=2
```

```math
\sum I_xI_y=1(0)+0(1)+1(1)=1
```

```math
-\sum I_xI_t=-[1(-2)+0(-1)+1(-4)]=6
```

```math
-\sum I_yI_t=-[0(-2)+1(-1)+1(-4)]=5.
```

**③ 정규방정식 작성**

```math
\begin{bmatrix}2&1\\1&2\end{bmatrix}\begin{bmatrix}u\\v\end{bmatrix}
=\begin{bmatrix}6\\5\end{bmatrix}.
```

**④ 역행렬 계산**

일반적인 $`2\times2`$ 역행렬은:

```math
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}
=\frac1{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix},\qquad ad-bc\ne0.
```

대각의 위치를 서로 바꾸고 나머지 두 원소의 부호를 바꾼 뒤 행렬식으로 나눈다.

```math
\det G=2(2)-1(1)=3
```

```math
G^{-1}=\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}.
```

**⑤ 이동량 계산**

```math
\begin{bmatrix}u\\v\end{bmatrix}
=\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}\begin{bmatrix}6\\5\end{bmatrix}
=\frac13\begin{bmatrix}12-5\\-6+10\end{bmatrix}
=\boxed{\begin{bmatrix}7/3\\4/3\end{bmatrix}}.
```

이동량이 정수일 필요는 없다. $`7/3`$픽셀처럼 Subpixel displacement(픽셀보다 세밀한 이동량)도 추정한다.

**⑥ 원래 식에 넣어 오차 확인**

```math
e_1=7/3-2=1/3,\qquad e_2=4/3-1=1/3
```

```math
e_3=7/3+4/3-4=11/3-12/3=-1/3
```

```math
E=(1/3)^2+(1/3)^2+(-1/3)^2=\boxed{1/3}.
```

처음 두 식만 만족시키는 $`(2,1)`$은 셋째 식 오차가 $`-1`$이라 $`E=1`$이다. 최소제곱 해는 오차를 나눠 가지면서 전체 제곱 합을 더 작게 만든다.

---

## 7. Weighted window(가중치를 준 창)

### 7.1 중심 가까운 점을 더 반영하기

창 중심에서 먼 픽셀은 다른 물체나 다른 이동을 포함할 수 있다. 중심에 가까운 점에 더 큰 가중치를 주어 공통 이동 추정에 더 반영한다.

픽셀 $`i`$의 **제곱 오차에 곱하는 가중치**를 $`q_i\ge0`$이라고 정의하자.

```math
\boxed{E_W=\sum_i q_i(I_x(p_i)u+I_y(p_i)v+I_t(p_i))^2}.
```

예를 들어 오차가 같은 두 점에서 $`q_1=4`$, $`q_2=1`$이면 첫 점의 오차가 전체 목적함수에 네 배 크게 반영된다.

### 7.2 가중치 행렬과 정규방정식

Diagonal matrix(대각 행렬)는 대각선에만 값이 있고 나머지는 0인 행렬이다.

```math
W=\operatorname{diag}(q_1,\ldots,q_N),\qquad
E_W=(A\mathbf d-\mathbf b)^TW(A\mathbf d-\mathbf b).
```

픽셀별 오차에 $`q_i`$를 곱한 합이 된다. $`u`$에 대한 미분을 한 번 풀면:

```math
\frac{\partial E_W}{\partial u}
=2\sum_i q_iI_x(p_i)[I_x(p_i)u+I_y(p_i)v+I_t(p_i)]=0.
```

$`v`$도 같은 방식으로 미분해 두 식을 묶으면:

```math
\boxed{A^TWA\mathbf d=A^TW\mathbf b}
```

```math
\boxed{\mathbf d=(A^TWA)^{-1}A^TW\mathbf b}
```

단, $`A^TWA`$의 역행렬이 존재해야 한다. 합으로 쓰면:

```math
\begin{bmatrix}\sum q_iI_x^2&\sum q_iI_xI_y\\\sum q_iI_xI_y&\sum q_iI_y^2\end{bmatrix}
\begin{bmatrix}u\\v\end{bmatrix}
=-\begin{bmatrix}\sum q_iI_xI_t\\\sum q_iI_yI_t\end{bmatrix}.
```

**일반 최소제곱의 각 픽셀 항에 $`q_i`$를 한 번씩 곱하는 것**이다.

### 7.3 식에 곱하는 값과 오차 가중치를 구분하기

한 픽셀의 방정식 양변에 $`w_i`$를 곱했다면, 그 식의 오차도 $`w_ie_i`$가 된다. 이를 제곱하면:

```math
 (w_ie_i)^2=w_i^2e_i^2.
```

따라서 <strong>식에 곱하는 값이 $`w_i`$이면, 제곱 오차의 가중치는 $`q_i=w_i^2`$</strong>이다. 제곱 오차에 가중치 4를 주고 싶으면 방정식에는 $`\sqrt4=2`$를 곱한다.

```math
D=\operatorname{diag}(w_i)\quad\Rightarrow\quad
\min\|D(A\mathbf d-\mathbf b)\|^2
```

```math
\Rightarrow A^TD^TDA\mathbf d=A^TD^TD\mathbf b.
```

대각 실수 행렬이면 $`D^TD=\operatorname{diag}(w_i^2)=W`$이다. 이 관계를 사용하면 7.2와 같은 식이다.

> [!IMPORTANT]
> **가중치 표기 읽기**\
> $`W`$를 **제곱 오차에 곱하는 가중치 행렬**로 정의했다면 $`A^TWA`$를 쓴다.\
> 방정식 자체에 곱하는 행렬을 $`D`$로 정의했다면 $`A^TD^TDA`$를 쓴다.\
> 무엇에 곱한 가중치인지 먼저 확인하면 제곱을 빠뜨리거나 두 번 적용하지 않는다.

### 7.4 가중 계산 예시

6.5와 같은 세 식에 제곱 오차 가중치 $`(q_1,q_2,q_3)=(1,1,2)`$를 주자. 세 번째 식을 두 배 중요하게 반영한다.

```math
\sum q_iI_x^2=1(1)+1(0)+2(1)=3
```

```math
\sum q_iI_y^2=1(0)+1(1)+2(1)=3
```

```math
\sum q_iI_xI_y=1(0)+1(0)+2(1)=2
```

```math
-\sum q_iI_xI_t=-[-2+0-8]=10
```

```math
-\sum q_iI_yI_t=-[0-1-8]=9.
```

따라서:

```math
\begin{bmatrix}3&2\\2&3\end{bmatrix}\begin{bmatrix}u\\v\end{bmatrix}
=\begin{bmatrix}10\\9\end{bmatrix}.
```

```math
\det G_W=3(3)-2(2)=5
```

```math
\begin{bmatrix}u\\v\end{bmatrix}
=\frac15\begin{bmatrix}3&-2\\-2&3\end{bmatrix}\begin{bmatrix}10\\9\end{bmatrix}
=\frac15\begin{bmatrix}30-18\\-20+27\end{bmatrix}
=\boxed{\begin{bmatrix}12/5\\7/5\end{bmatrix}}.
```

**세 번째 식**의 오차를 확인하면:

```math
u+v-4=12/5+7/5-4=-1/5.
```

가중치를 주기 전의 $`-1/3`$보다 0에 가까워졌다. 대신 처음 두 식의 오차는 각각 $`2/5`$로 커진다. 더 중요하게 둔 식에 더 맞추는 결과이다.

---

## 8. Is it solvable?(이동을 안정적으로 구할 수 있을까?)

### 8.1 역행렬이 존재해야 한다

```math
G=A^TA=\begin{bmatrix}S_{xx}&S_{xy}\\S_{xy}&S_{yy}\end{bmatrix}
```

```math
S_{xx}=\sum I_x^2,\quad S_{xy}=\sum I_xI_y,\quad S_{yy}=\sum I_y^2.
```

```math
\boxed{\det G=S_{xx}S_{yy}-S_{xy}^2}.
```

$`\det G=0`$이면 위의 역행렬 공식으로 두 이동 성분을 유일하게 구할 수 없다. **픽셀이 많아도 모두 같은 방향 정보만 주면 부족하다.**

예를 들어 모든 픽셀이 $`I_y=0`$이면 각 식은 $`I_xu=-I_t`$여서 $`v`$가 아예 없다. 세로 이동을 바꾸어도 이 식들에는 영향을 주지 않는다.

### 8.2 Eigenvalues(고유값)는 무엇을 알려 줄까?

$`G`$의 두 Eigenvalues(고유값)를 $`\lambda_1\ge\lambda_2\ge0`$으로 둔다. 두 고유값은 창의 밝기 변화가 **서로 수직인 두 주요 방향에서 얼마나 충분한지**를 나타낸다. 반드시 가로·세로 축 각각의 값인 것은 아니다.

![평탄 영역 경계 영역 텍스처 영역의 차이](17_optical_flow_assets/patch_conditions.png)

| 영역 | 고유값 | 이동 추정 |
|---|---|---|
| Flat region(평탄한 영역) | 둘 다 작음 | 무늬가 거의 없어 어느 쪽으로 움직였는지 알기 어렵다. |
| Edge(경계) | 하나는 크고 하나는 작음 | 경계를 가로지르는 이동은 알기 쉽지만, 경계선을 따라가는 이동은 모호하다. |
| Corner / texture(코너·질감) | 둘 다 충분히 큼 | 서로 다른 방향의 변화가 있어 두 이동 성분을 구하기 좋다. |

**그림 읽기:** 오른쪽 아래 빨간 박스는 거의 흰 바탕이라 두 고유값이 작다. 상자와 바탕의 경계에 놓인 빨간 박스는 한 방향 변화가 강하다. 왼쪽 파란 박스는 인쇄 무늬가 있어 여러 방향 밝기 변화를 포함한다.

### 8.3 단순히 역행렬만 존재하면 충분할까?

수학적으로 역행렬이 있어도, 한 고유값이 매우 작으면 작은 측정 오차가 큰 이동 오차로 증폭될 수 있다.

```math
\boxed{\lambda_2\text{가 충분히 크고},\qquad
\frac{\lambda_1}{\lambda_2}\text{가 지나치게 크지 않아야 한다.}}
```

$`\lambda_1\ge\lambda_2`$이므로 작은 값인 $`\lambda_2`$가 충분히 크면 두 값 모두 충분히 크다. 비율은 Condition number(조건수)의 판단에 연결되며, 여기서는 $`\lambda_2>0`$일 때 생각한다.

**보충 비교 예시**

| $`G`$ | 고유값 | 판단 |
|---|---|---|
| $`\begin{bmatrix}0&0\\0&0\end{bmatrix}`$ | $`0,0`$ | 정보 없음, 역행렬 없음 |
| $`\begin{bmatrix}10&0\\0&0\end{bmatrix}`$ | $`10,0`$ | 한 방향만 알 수 있음 |
| $`\begin{bmatrix}10&0\\0&0.01\end{bmatrix}`$ | $`10,0.01`$ | 역행렬은 있지만 한 방향이 매우 약함. 비율 1000 |
| $`\begin{bmatrix}10&0\\0&8\end{bmatrix}`$ | $`10,8`$ | 두 방향 모두 충분하다면 좋은 후보. 비율 1.25 |

이 표는 고유값의 역할을 비교하는 예시이다. 실제로 ‘충분히 크다’고 판단하는 임계값 $`\varepsilon`$은 미분값의 배율과 잡음 수준에 따라 정한다.

### 8.4 Harris corner(해리스 코너)와 연결하기

```math
G=\begin{bmatrix}\sum I_x^2&\sum I_xI_y\\\sum I_xI_y&\sum I_y^2\end{bmatrix}
```

이 구조는 Harris corner에서 사용한 Structure tensor(구조 텐서)와 연결된다. 코너는 여러 방향으로 밝기 변화가 있으므로 Optical flow의 두 이동 성분을 추정하기에도 유리하다. **코너 검출은 추적할 점을 고르는 단계**, Lucas–Kanade는 **그 점이 어디로 이동했는지 구하는 단계**로 연결할 수 있다.

### 8.5 창 크기의 Trade-off(상충 관계)

| 창이 너무 작으면 | 창이 너무 크면 |
|---|---|
| 사용할 식이 적고 방향 정보가 부족할 수 있다. | 다른 물체·서로 다른 이동이 섞일 수 있다. |
| 잡음의 영향을 많이 받을 수 있다. | 모든 점의 이동이 같다는 가정이 깨질 수 있다. |

큰 창이 언제나 더 좋은 것은 아니다. 충분한 밝기 변화와 비슷한 이동을 함께 포함하는 창이 필요하다.

---

## 9. Iterative Lucas–Kanade(반복형)의 기본 생각

> [!NOTE]
> **보충 개념**\
> 이 절은 앞의 작은 이동 근사를 반복해서 사용하는 생각을 이해하기 위한 설명이다. 새로운 행렬 풀이법을 추가로 외우기보다, **남은 이동을 조금씩 보정한다**는 의미를 먼저 잡는다.

한 번의 1차 근사는 큰 이동을 정확히 설명하기 어려울 수 있다. 그래서 현재 추정으로 두 영상을 맞춰 본 다음, 아직 남은 작은 이동을 다시 추정한다.

1. 현재 이동 추정값 $`(u^{(k)},v^{(k)})`$으로 다음 영상의 위치를 맞춘다.
2. 맞춘 상태의 밝기 차이와 공간 미분으로 작은 보정량 $`(\Delta u,\Delta v)`$를 구한다.
3. 현재 추정에 보정량을 더한다.

```math
u^{(k+1)}=u^{(k)}+\Delta u,\qquad
v^{(k+1)}=v^{(k)}+\Delta v.
```

4. 보정량이나 오차가 충분히 작아질 때까지 반복한다.

여기서 $`k`$는 프레임 번호가 아니라 **반복 계산 횟수**이다. 반복 과정에서는 이동한 위치의 밝기와 잔여 오차를 다시 계산한다. 처음 구한 같은 이동값을 그대로 계속 더하는 것이 아니다. 이동이 너무 크거나 무늬가 모호하면 반복만으로 항상 해결되지는 않는다.

---
