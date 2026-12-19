# 12. Corner Detection(코너 검출)

## 0. 전체 흐름 먼저 보기

### 0.1 이번 강의에서 찾는 것은 무엇일까?

지난 강의에서는 Edge(경계)를 찾았다. 이번에는 경계 중에서도 <strong>두 방향 이상의 경계가 만나는 Corner(코너)</strong>를 찾는다.

예를 들어 사각형의 변을 따라 있는 점은 Edge point(경계점)이고, 변 두 개가 만나는 꼭짓점은 Corner point(코너점)이다. 실제 영상에서는 딱딱한 사각형뿐 아니라, 주변 밝기 변화가 여러 방향으로 뚜렷한 점도 코너처럼 검출할 수 있다.

**핵심 질문:** 같은 영상에서 작은 창으로 보는 위치를 조금 옮겨 보자. 원래 창과 옮긴 창의 밝기값을 비교했을 때, **어느 방향으로 옮겨도 많이 달라지는 곳은 어디일까?** 그런 곳을 Corner(코너) 후보로 찾는다.

| 단계 | 하는 일 | 쉽게 읽기 |
|---|---|---|
| Moravec method(모라벡 방법) | 여러 방향으로 이동한 영역과 원래 영역을 비교 | 어느 방향으로 움직여도 많이 달라지는 곳 찾기 |
| Harris matrix(해리스 행렬) $`M`$ | 가로·세로 밝기 변화 정보를 모음 | 주변의 변화 방향을 숫자 네 개로 정리 |
| Eigenvalues(고유값) $`\lambda_1,\lambda_2`$ | 두 주방향의 변화 크기를 확인 | 한 방향만 큰지, 두 방향 모두 큰지 확인 |
| Corner response(코너 점수) $`R`$ | 코너다운 정도를 계산 | 코너 후보에 점수 주기 |
| Thresholding(임계값 처리) + NMS(비최대 억제) | 낮은 점수와 주변보다 작은 점수를 제거 | 강하고 뚜렷한 후보만 남기기 |
| Subpixel refinement(서브픽셀 위치 보정) | 코너 위치를 소수 좌표로 보정 | 예: $`(10,20)`$을 $`(10.3,19.8)`$로 더 세밀하게 추정 |

> [!TIP]
> **먼저 이해할 한 문장**\
> **어느 방향으로 조금 움직여도 영상 패턴이 많이 달라지는 위치가 코너 후보이다.**

### 0.2 기호를 먼저 구분하기

| 기호 | 뜻 | 주의할 점 |
|---|---|---|
| $`I(x,y)`$ | Image intensity(영상 밝기) | 위치 $`(x,y)`$의 픽셀 값 |
| $`I_x,I_y`$ | Partial derivatives(가로·세로 편미분) | 밝기 자체가 아니라 방향별 밝기 변화율 |
| $`W`$ | Window(작은 비교 영역) | 한 픽셀 주변의 여러 픽셀을 묶은 영역 |
| $`\Delta x,\Delta y`$ | Shift(이동량) | 비교 영역을 얼마나 움직이는가 |
| $`M`$ | Second-moment matrix(이차 모멘트 행렬) | 주변 미분값의 제곱·곱을 모은 $`2\times2`$ 행렬 |
| $`R`$ | Corner response(코너 점수) | 원본 밝기값과 다름 |
| $`q`$ | Corner position(코너 위치) | 마지막 부분에서는 구하고 싶은 좌표 벡터 |

---

## 1. Flat, Edge, Corner(평탄 영역·경계·코너) 구분하기

### 1.1 작은 창을 움직여 비교한다

Window(창)는 **영상에서 잘라 본 작은 영역**이다. 원래 창과 조금 옮긴 창의 픽셀 값을 대응시켜 비교한다.

![강의: 창의 이동과 Moravec 방법](12_corner_assets/moravec_shifts.png)

**그림 읽기:** 가운데의 노란 작은 창을 기준으로, 위·아래·좌·우로 이동한 창을 비교하는 도식이다. $`a,b,c,d`$는 그림의 각 이동에 대해 계산한 **차이 점수**를 뜻한다. 그림의 네 방향 비교를 먼저 이해하면 된다.

| 영역 | 창을 경계를 따라 이동 | 창을 경계를 가로질러 이동 | 판단 |
|---|---|---|---|
| Flat region(평탄 영역) | 거의 달라지지 않음 | 거의 달라지지 않음 | 어느 방향으로 움직여도 변화가 작음 |
| Edge(경계) | 변화가 작음 | 변화가 큼 | 변화가 작은 방향이 남아 있음 |
| Corner(코너) | 두 경계가 있어 한 경계를 따라가도 다른 경계를 가로지르게 됨 | 변화가 큼 | 모든 방향에서 변화가 큼 |

예를 들어 **왼쪽은 어둡고 오른쪽은 밝은 세로 경계**를 생각해 보자.

- 창을 위아래로 움직이면 같은 밝기 패턴을 계속 보므로 변화가 작다.
- 창을 좌우로 움직이면 창 안의 어두운 부분과 밝은 부분의 비율이 바뀌므로 변화가 크다.
- 따라서 한 방향만 크게 변하는 이 위치는 코너보다 경계에 가깝다.

### 1.2 왜 Minimum(최솟값)을 확인할까?

강의에서는 다음 기준을 제시한다.

```math
\text{Cornerness(코너 정도)}=\min(a,b,c,d)
```

```math
\min(a,b,c,d)>T
```

$`T`$는 Threshold(임계값), 즉 코너라고 판단하기 위한 기준 점수이다.

**가장 작은 변화조차 크다면, 확인한 모든 이동 방향에서 변화가 크다는 뜻**이다.

> [!NOTE]
> **보충 계산 예시**\
> 경계 후보의 점수가 $`(100,120,2,3)`$이라면, 최댓값은 120이지만 최솟값은 2이다. 변화가 거의 없는 방향이 있으므로 코너로 보기 어렵다.
>
> 코너 후보의 점수가 $`(80,90,70,85)`$라면 최솟값도 70이다. $`T=50`$일 때 $`70>50`$이므로 코너 후보로 선택한다.

> [!NOTE]
> **방향에 대한 주의**\
> 이상적인 코너는 모든 작은 이동 방향에서 변화가 크다. Moravec의 그림은 제한된 이동 방향을 검사한다. Harris는 이후의 행렬을 통해 여러 방향의 변화 성질을 표현한다.

---

## 2. SSD(제곱 차이의 합) 계산하기

### 2.1 픽셀 차이를 제곱해서 더한다

<strong>SSD: Sum of Squared Differences(제곱 차이의 합)</strong>는 원래 창과 이동한 창이 얼마나 다른지 나타낸다.

```math
E(\Delta x,\Delta y)
=\sum_{(x_k,y_k)\in W}
\left[I(x_k,y_k)-I(x_k+\Delta x,y_k+\Delta y)\right]^2
```

| 식의 부분 | 쉽게 읽기 |
|---|---|
| $`(x_k,y_k)\in W`$ | 작은 창 안에 있는 픽셀들을 하나씩 확인 |
| $`I(x_k,y_k)`$ | 원래 위치의 밝기 |
| $`I(x_k+\Delta x,y_k+\Delta y)`$ | 이동한 위치의 밝기 |
| 두 값의 차이 | 이동 전후에 얼마나 달라졌는가 |
| 제곱 $`[\cdots]^2`$ | 양수·음수 차이가 서로 상쇄되지 않도록 하고 큰 차이를 더 크게 반영 |
| $`\sum`$ | 창 안의 모든 픽셀 결과를 더함 |

> [!NOTE]
> **강의 표기와 연결**\
> 강의 8쪽은 이를 위치 $`(x,y)`$에서의 Autocorrelation function(자기상관 함수) $`f(x,y)`$로 표기한다. 여기서는 이동량에 따른 차이라는 점이 드러나도록 $`E(\Delta x,\Delta y)`$라고 쓴다. 이 강의의 식은 밝기의 곱을 더하는 형태가 아니라 **이동 전후 밝기 차이의 제곱 합**이다.

### 2.2 SSD 계산 예시

**보충 계산 예시:** 한 창 안의 네 픽셀을 비교한다고 하자.

| 픽셀 | 원래 밝기 | 이동 후 밝기 | 차이 | 차이의 제곱 |
|---|---:|---:|---:|---:|
| 1 | 10 | 12 | $`10-12=-2`$ | $`(-2)^2=4`$ |
| 2 | 20 | 18 | $`20-18=2`$ | $`2^2=4`$ |
| 3 | 30 | 35 | $`30-35=-5`$ | $`(-5)^2=25`$ |
| 4 | 40 | 37 | $`40-37=3`$ | $`3^2=9`$ |

```math
E=4+4+25+9=42
```

SSD가 작으면 두 창이 비슷하고, 크면 많이 다르다. 이 계산을 여러 이동 방향에 대해 반복한다.

---

## 3. Harris Corner(해리스 코너): SSD를 행렬로 정리하기

![강의: Taylor 근사에서 Harris 행렬까지](12_corner_assets/harris_taylor.png)

### 3.1 First-order approximation(1차 근사)은 무엇일까?

작은 이동 후의 밝기를 매번 직접 비교하는 대신, 현재 위치의 **밝기 변화율**로 이동 후 밝기를 근사한다.

```math
I(x_k+\Delta x,y_k+\Delta y)
\approx I(x_k,y_k)+I_x(x_k,y_k)\Delta x+I_y(x_k,y_k)\Delta y
```
```math
이동 후 밝기
\approx 현재 밝기 + 가로 이동에 따른 변화량 + 세로 이동에 따른 변화량
```

이를 First-order Taylor expansion(1차 테일러 전개)이라고 한다.

- $`I_x\Delta x`$: 가로로 이동해서 생기는 밝기 변화량의 근사.
- $`I_y\Delta y`$: 세로로 이동해서 생기는 밝기 변화량의 근사.
- 두 변화량을 원래 밝기에 더하면 이동 후 밝기를 추정할 수 있다.
- 이동이 충분히 작다는 가정 아래 사용하는 근사이다.

> [!NOTE]
> **보충 계산 예시**\
> 현재 밝기가 100, $`I_x=4`$, $`I_y=-2`$이고, $`\Delta x=0.5`$, $`\Delta y=1`$이라면:
>
> ```math
> I_{\text{이동 후}}\approx100+4(0.5)+(-2)(1)=100+2-2=100
> ```
>
> 가로 이동은 밝기를 2 증가시키고, 세로 이동은 2 감소시키므로 이 이동에서는 변화가 서로 상쇄된다. 한 픽셀의 한 이동 결과만으로 코너를 판단하지 않고, **창 안의 여러 픽셀과 여러 이동 방향**을 함께 본다.

### 3.2 SSD에 근사식을 대입하기

식을 짧게 쓰기 위해 각 픽셀의 미분값을 $`I_x,I_y`$로 표시한다.

먼저 이동 전후 밝기 차이는 다음과 같다.

```math
\begin{aligned}
I_{\text{원래}}-I_{\text{이동 후}}
&\approx I-[I+I_x\Delta x+I_y\Delta y]\\
&=-I_x\Delta x-I_y\Delta y
\end{aligned}
```

전체에 붙은 마이너스는 제곱하면 사라진다.

```math
(-I_x\Delta x-I_y\Delta y)^2
=(I_x\Delta x+I_y\Delta y)^2
```

따라서:

```math
E(\Delta x,\Delta y)
\approx\sum_W(I_x\Delta x+I_y\Delta y)^2
```

### 3.3 제곱을 전개하고 같은 항끼리 모으기

$`(u+v)^2=u^2+2uv+v^2`$를 사용한다.

```math
(I_x\Delta x+I_y\Delta y)^2
=I_x^2\Delta x^2+2I_xI_y\Delta x\Delta y+I_y^2\Delta y^2
```

창 전체에서 같은 이동량 $`\Delta x,\Delta y`$를 사용하므로, 이동량은 합 밖으로 뺄 수 있다.

```math
\begin{aligned}
E(\Delta x,\Delta y)
&\approx\sum_W\left(I_x^2\Delta x^2+2I_xI_y\Delta x\Delta y+I_y^2\Delta y^2\right)\\[4pt]
&=\left(\sum_W I_x^2\right)\Delta x^2
+2\left(\sum_W I_xI_y\right)\Delta x\Delta y
+\left(\sum_W I_y^2\right)\Delta y^2
\end{aligned}
```

다음 세 값을 정의한다.

```math
A=\sum_W I_x^2,\qquad
B=\sum_W I_xI_y,\qquad
C=\sum_W I_y^2
```

그러면:

```math
E(\Delta x,\Delta y)\approx A\Delta x^2+2B\Delta x\Delta y+C\Delta y^2
```

### 3.4 왜 $`2\times2`$ 행렬이 나올까?

이동량이 가로·세로 **두 개**이므로, 이들의 제곱과 곱의 계수를 $`2\times2`$ 행렬에 담는다.

```math
M=\begin{bmatrix}A&B\\B&C\end{bmatrix}
=\begin{bmatrix}
\sum_W I_x^2&\sum_W I_xI_y\\
\sum_W I_xI_y&\sum_W I_y^2
\end{bmatrix}
```

행렬 곱을 직접 계산하면 기존 식이 그대로 나온다.

```math
M\begin{bmatrix}\Delta x\\\Delta y\end{bmatrix}
=\begin{bmatrix}A\Delta x+B\Delta y\\B\Delta x+C\Delta y\end{bmatrix}
```

```math
\begin{aligned}
\begin{bmatrix}\Delta x&\Delta y\end{bmatrix}
M\begin{bmatrix}\Delta x\\\Delta y\end{bmatrix}
&=\Delta x(A\Delta x+B\Delta y)+\Delta y(B\Delta x+C\Delta y)\\
&=A\Delta x^2+B\Delta x\Delta y+B\Delta x\Delta y+C\Delta y^2\\
&=A\Delta x^2+2B\Delta x\Delta y+C\Delta y^2
\end{aligned}
```

따라서 강의의 핵심 관계는 다음과 같다.

```math
\boxed{
E(\Delta x,\Delta y)\approx
\begin{bmatrix}\Delta x&\Delta y\end{bmatrix}
M
\begin{bmatrix}\Delta x\\\Delta y\end{bmatrix}
}
```

> [!IMPORTANT]
> **행렬 $`M`$의 역할**\
> $`M`$은 이미지 파일이나 밝기값 하나가 아니다. **작은 영역에서 가로·세로 밝기가 어떻게 변하는지 정리한 숫자 네 개**이다. 각 위치마다 그 위치 주변의 $`M`$을 계산한다.
>
> 두 대각선 밖의 값이 같은 것은 $`I_xI_y=I_yI_x`$이기 때문이다. 이런 행렬을 Symmetric matrix(대칭 행렬)라고 한다.

---

## 4. Eigenvalues(고유값)와 그래프 이해하기

### 4.1 고유값은 ‘두 주방향의 변화 크기’로 이해하기

모든 영상의 경계가 가로·세로에 맞춰 놓이지는 않는다. 대각선 경계도 있으므로, $`I_x`$와 $`I_y`$만 따로 보면 구조를 이해하기 어려울 수 있다.

행렬 $`M`$은 **서로 수직인 두 주방향**으로 정리할 수 있다. 이 방향이 Eigenvector(고유벡터) 방향이고, 각 방향에서 단위 이동했을 때 근사 변화 점수의 크기가 Eigenvalue(고유값)이다.

```math
D=\begin{bmatrix}\lambda_1&0\\0&\lambda_2\end{bmatrix}
```

> [!NOTE]
> **대각 행렬이 되는 조건**\
> 일반적인 영상 좌표에서 $`M`$의 대각선 밖 항 $`B`$는 0이 아닐 수 있다. **고유벡터에 맞춘 주축 좌표**에서 위의 대각 행렬로 표현할 수 있다. 강의 9쪽의 기울어진 그래프에서 10쪽의 주축 그래프로 바뀌는 관계를 이렇게 읽으면 된다.

### 4.2 강의의 타원 그래프 읽기

| 원래 좌표에서 본 변화 분포: 강의 9쪽 | 주축에 맞춰 본 변화 분포: 강의 10쪽 |
|---|---|
| ![원래 좌표](12_corner_assets/matrix_original.png) | ![주축 좌표](12_corner_assets/matrix_principal.png) |

강의의 노란 타원은 **밝기 미분값들의 퍼짐을 개념적으로 그린 그림**으로 읽는다.

- 가로축과 세로축: 두 방향의 밝기 변화 성분.
- 길게 퍼진 방향: 변화가 큰 주방향.
- 짧게 퍼진 방향: 변화가 작은 주방향.
- 두 주방향 모두 크게 퍼지면: 두 방향의 변화가 모두 크므로 코너에 가깝다.
- 한 방향으로만 길게 퍼지면: 한 방향 변화만 큰 경계에 가깝다.
- 원점 주변에 작게 모이면: 두 방향 변화가 작은 평탄 영역에 가깝다.

### 4.3 Flat, Edge, Corner 판단 기준

| 영역                 | $`\lambda_1,\lambda_2`$ | 뜻                           |
| ------------------ | --------------------- | --------------------------- |
| Flat region(평탄 영역) | 둘 다 작음                | 어느 방향으로 움직여도 변화가 작음         |
| Edge(경계)           | 하나는 크고 다른 하나는 작음      | 크게 변하는 방향과 거의 변하지 않는 방향이 있음 |
| Corner(코너)         | 둘 다 큼                 | 변화가 가장 작은 주방향에서도 변화가 큼      |

강의의 ‘0 eigenvalue → flat’은 이상적인 경우의 표현이다. 실제 영상에서는 잡음 때문에 정확히 0이 아닐 수 있으므로 **둘 다 작다**로 이해한다.

### 4.4 정사각형 그림의 $`I_x,I_y`$ 읽기

![강의: 정사각형의 방향별 미분](12_corner_assets/square_derivatives.png)

**그림 읽기:** 위의 밝은 사각형은 원영상의 구조를 보여준다. 그 아래 그림들은 방향별 변화가 어느 경계에서 나타나는지 표현한다.

- $`I_x`$: 좌우로 이동할 때 밝기가 바뀌는 **세로 변**에서 큰 크기의 미분 응답이 생긴다.
- $`I_y`$: 위아래로 이동할 때 밝기가 바뀌는 **가로 변**에서 큰 크기의 미분 응답이 생긴다.
- 사각형 꼭짓점 주변: 세로 변과 가로 변이 함께 있어 두 종류의 변화가 모두 나타난다.
- 사각형 내부나 바깥의 균일한 영역: 두 방향 모두 변화가 작다.

강의의 아래 왼쪽 네 점은 꼭짓점 위치를 강조한다. 각 미분의 부호까지 보여주는 원본 수치 배열로 해석할 필요는 없다.

> [!IMPORTANT]
> **영상 전체가 아니라 ‘주변 창’을 본다**\
> 같은 사각형 영상에서도 내부의 창은 Flat, 변 위의 창은 Edge, 꼭짓점의 창은 Corner가 된다. 강의 문장 ‘둘 다 작으면 평탄 영역’은 두 고유값이 작은 **해당 위치의 주변 영역**에 대한 조건이다.

### 4.5 Rotation invariance(회전 불변성)

![강의: 회전과 고유값](12_corner_assets/rotation.png)

사각형을 회전하면 경계 방향도 바뀌므로 미분값의 주방향이 돌아간다. 따라서 Eigenvectors(고유벡터)는 변하지만, 이상적인 좌표 회전에서는 **Eigenvalues(고유값)는 유지**된다.

코너는 사각형을 기울였다고 해서 경계점으로 바뀌지 않는다. Harris는 고유값으로 구조를 판단하므로 이런 회전에 대응할 수 있다.

> [!NOTE]
> **작은 식으로 확인하기**\
> 회전 행렬을 $`Q`$라고 하면 $`M'=QMQ^T`$이다. $`Mv=\lambda v`$인 방향 $`v`$에 대해:
>
> ```math
> M'(Qv)=QMQ^TQv=QMv=\lambda(Qv)
> ```
>
> 방향은 $`v`$에서 $`Qv`$로 회전하지만 $`\lambda`$는 그대로이다. 실제 디지털 영상 회전은 보간·픽셀화 때문에 수치가 조금 달라질 수 있다.

### 4.6 고유값 계산: 행렬의 대각선 밖 값이 0인 경우

**보충 계산 예시:**

```math
M=\begin{bmatrix}100&0\\0&4\end{bmatrix}
```

가로 단위 방향 $`v_x=[1,0]^T`$를 곱하면:

```math
Mv_x=\begin{bmatrix}100\\0\end{bmatrix}=100v_x
```

세로 단위 방향 $`v_y=[0,1]^T`$를 곱하면:

```math
Mv_y=\begin{bmatrix}0\\4\end{bmatrix}=4v_y
```

따라서 두 고유값은 $`100,4`$이다. 한쪽에 비해 다른 쪽이 매우 작으므로 경계에 가까운 구조이다.

### 4.7 고유값 계산: 일반적인 $`2\times2`$ 행렬

다음은 강의의 고유값을 직접 계산하기 위한 **보충 계산 도구**이다.

```math
M=\begin{bmatrix}A&B\\B&C\end{bmatrix}
```

고유값은 다음 식을 만족한다. $`I_2`$는 대각선에 1이 있는 $`2\times2`$ Identity matrix(단위 행렬)이다.

```math
\det(M-\lambda I_2)=0
```

행렬식과 괄호를 전개한다.

```math
\begin{aligned}
\det\begin{bmatrix}A-\lambda&B\\B&C-\lambda\end{bmatrix}
&=(A-\lambda)(C-\lambda)-B^2\\
&=AC-A\lambda-C\lambda+\lambda^2-B^2
\end{aligned}
```

따라서 다음 이차방정식이 된다.

```math
\lambda^2-(A+C)\lambda+(AC-B^2)=0
```

근의 공식을 사용하면:

```math
\lambda_{1,2}
=\frac{(A+C)\pm\sqrt{(A+C)^2-4(AC-B^2)}}{2}
```

루트 안을 정리한다.

```math
\begin{aligned}
(A+C)^2-4(AC-B^2)
&=A^2+2AC+C^2-4AC+4B^2\\
&=(A-C)^2+4B^2
\end{aligned}
```

```math
\boxed{\lambda_{1,2}=\frac{A+C\pm\sqrt{(A-C)^2+4B^2}}{2}}
```

**보충 계산 예시:** $`M=\begin{bmatrix}5&3\\3&5\end{bmatrix}`$이면:

```math
\lambda_{1,2}=\frac{5+5\pm\sqrt{(5-5)^2+4(3)^2}}2
=\frac{10\pm6}{2}
```

```math
\lambda_1=8,\qquad\lambda_2=2
```

이 경우 대각선의 5, 5를 고유값이라고 읽으면 안 된다. 대각선 밖 값 3이 있으므로 고유값 계산이 필요하다.

---

## 5. Corner response(코너 점수): Harris와 Shi–Tomasi

![강의: 두 코너 점수와 국소 최댓값](12_corner_assets/response_formulas.png)

### 5.1 Determinant(행렬식)와 Trace(대각합)

```math
M=\begin{bmatrix}A&B\\B&C\end{bmatrix}
```

```math
\det(M)=AC-B^2=\lambda_1\lambda_2
```

```math
\operatorname{tr}(M)=A+C=\lambda_1+\lambda_2
```

- Determinant(행렬식): 여기서는 **두 대각선 곱의 차이**이다.
- Trace(대각합): **왼쪽 위와 오른쪽 아래 값을 더한 것**이다.
- $`\operatorname{tr}(M)^2`$는 대각합을 먼저 구한 뒤 제곱한다. $`A^2+C^2`$로 계산하지 않는다.

### 5.2 Harris response(해리스 코너 점수)

강의의 $`k`$는 0.04이다.

```math
\boxed{R_H=\det(M)-k[\operatorname{tr}(M)]^2}
```

```math
R_H=(AC-B^2)-0.04(A+C)^2
```

고유값으로 쓰면:

```math
R_H=\lambda_1\lambda_2-0.04(\lambda_1+\lambda_2)^2
```

두 고유값이 모두 크면 곱도 크다. 하지만 하나만 크고 다른 하나가 작으면, 곱에 비해 대각합의 제곱이 커져 점수가 음수가 될 수 있다.

> [!TIP]
> **계산 순서**\
> **행렬식 → 대각합 → 대각합의 제곱 → $`0.04`$ 곱하기 → 빼기.**
>
> Harris 점수만 구하는 문제라면 고유값을 직접 구하지 않고 $`M`$의 값으로 계산할 수 있다.

### 5.3 Shi–Tomasi response(시–토마시 코너 점수)

두 고유값 중 **작은 값을 코너 점수**로 사용한다.

```math
R_{ST}=\min(\lambda_1,\lambda_2)
```

코너는 두 주방향 모두 밝기 변화가 커야 한다. 따라서 **작은 고유값도 기준을 넘는지** 확인한다.

예를 들어 임계값이 50이라면:

| 두 고유값 | 코너 점수 | 판단 |
|---|---:|---|
| $`100,2`$ | $`2`$ | 한 방향의 변화가 작아 코너 후보에서 제외 |
| $`100,80`$ | $`80`$ | 두 값 모두 50을 넘어 코너 후보로 선택 |

**작은 값이 기준보다 크면, 나머지 큰 값도 당연히 기준보다 크다.** 따라서 작은 값 하나로 두 방향의 변화가 모두 충분한지 확인할 수 있다.

### 5.4 고유값 평면 그래프 읽기

![강의: 고유값 평면의 Flat, Edge, Corner](12_corner_assets/eigenvalue_regions.png)

**그림 읽기:** 가로축은 $`\lambda_1`$, 세로축은 $`\lambda_2`$이다. 영상의 위치 $`(x,y)`$를 그린 그래프가 아니다. **한 위치에서 구한 두 고유값을 좌표로 표시한 판단 지도**이다.

- 원점 근처: 둘 다 작음 → Flat(평탄 영역).
- 가로축 가까이 오른쪽: $`\lambda_1`$만 큼 → Edge(경계).
- 세로축 가까이 위쪽: $`\lambda_2`$만 큼 → Edge(경계).
- 대각선 주변에서 오른쪽 위: 둘 다 크고 비슷함 → 강한 Corner(코너) 점수.

| Harris 점수 | 일반적인 해석 |
|---|---|
| $`R_H`$가 0 근처이고 두 고유값도 작음 | 평탄 영역 |
| $`R_H<0`$ | 한 방향 변화가 우세한 경계형 구조 |
| $`R_H`$가 큰 양수 | 코너 후보; 임계값과 국소 최댓값 검사까지 필요 |

> [!NOTE]
> **‘크다’의 기준**\
> 밝기 범위, 미분값의 크기, 창 크기·가중치에 따라 점수의 크기가 바뀐다. $`R_H>0`$이라는 조건만으로 모든 코너를 확정하는 것이 아니다. 강의 알고리즘은 **임계값과 NMS**를 적용한다.

### 5.5 강의에 적힌 두 고유값 예시 계산하기

강의 14쪽의 손글씨는 $`(1,1000)`$과 $`(100,100)`$을 비교한다. **손글씨의 $`1\times1000-(1+1000)`$, $`100\times100-(100+100)`$ 표기는 본문의 Harris 공식에서 $`k`$와 제곱을 생략한 형태**이다. 따라서 손글씨 결과를 실제 Harris 점수로 사용하지 않는다.

본문 공식 $`R_H=\lambda_1\lambda_2-0.04(\lambda_1+\lambda_2)^2`$로 정확히 계산한다.

**경우 1: $`(\lambda_1,\lambda_2)=(1,1000)`$**

```math
\det(M)=1\times1000=1000
```

```math
\operatorname{tr}(M)=1+1000=1001
```

```math
1001^2=(1000+1)^2=1{,}000{,}000+2000+1=1{,}002{,}001
```

```math
\begin{aligned}
R_H&=1000-0.04(1{,}002{,}001)\\
&=1000-40{,}080.04\\
&=-39{,}080.04
\end{aligned}
```

한 방향만 매우 크므로 경계형 점수이다. Shi–Tomasi 점수는 $`\min(1,1000)=1`$이다.

**경우 2: $`(\lambda_1,\lambda_2)=(100,100)`$**

```math
\det(M)=100\times100=10{,}000
```

```math
\operatorname{tr}(M)=100+100=200
```

```math
\begin{aligned}
R_H&=10{,}000-0.04(200)^2\\
&=10{,}000-0.04(40{,}000)\\
&=10{,}000-1600\\
&=8400
\end{aligned}
```

두 방향 모두 커서 코너 후보 점수가 높다. Shi–Tomasi 점수는 $`\min(100,100)=100`$이다.

---

## 6. FDG에서 Harris 행렬까지: 가중치를 포함한 실제 계산

### 6.1 두 가지 $`\sigma`$의 역할

![강의: Harris의 미분과 가중 합 단계](12_corner_assets/harris_steps_1.png)

먼저 FDG: First Derivative of Gaussian(가우시안 1차 미분 필터)로 방향별 미분값을 구한다.

```math
I_x=\frac{\partial G(\sigma_a)}{\partial x}*I,
\qquad
I_y=\frac{\partial G(\sigma_a)}{\partial y}*I
```

- $`G`$: Gaussian kernel(가우시안 커널).
- $`*`$: Convolution(합성곱); 필터를 영상에 적용하는 연산.
- $`\sigma_a`$: 미분을 구하기 전에 고려하는 평활화의 범위.

이후 미분값의 곱을 주변에서 모을 때는 **별도의 가우시안 가중치**와 $`\sigma_b`$를 사용한다.

| 매개변수 | 사용되는 단계 | 역할 |
|---|---|---|
| $`\sigma_a`$ | FDG로 $`I_x,I_y`$ 구하기 | 잡음을 줄이면서 밝기 변화를 구함 |
| $`\sigma_b`$ | 주변의 미분값 제곱·곱을 모으기 | 어느 범위의 구조를 코너 판단에 반영할지 정함 |

두 값은 서로 다른 역할이다. $`\sigma_b`$ 단계는 원영상을 다시 미분하는 것이 아니라 **이미 구한 $`I_x^2,I_y^2,I_xI_y`$를 가중 합산**하는 단계이다.

### 6.2 미분값의 제곱과 곱

![강의: FDG와 미분값의 곱을 저장하는 코드](12_corner_assets/fdg_products.png)

각 픽셀에서 다음 세 값을 계산한다.

```math
I_x^2,\qquad I_y^2,\qquad I_xI_y
```

예를 들어 $`I_x=2`$, $`I_y=-3`$이면:

```math
I_x^2=4,\qquad I_y^2=9,\qquad I_xI_y=-6
```

제곱 항은 항상 0 이상이지만, 곱 항은 음수가 될 수 있다. 곱의 부호를 임의로 없애지 않는다.

### 6.3 Gaussian weight(가우시안 가중치)와 정규화

![강의: 주변 블록의 가중치 생성](12_corner_assets/block_weights.png)

현재 픽셀에서 상대 위치가 $`(i,j)`$인 이웃의 가중치는 중심에 가까울수록 크다.

```math
h(i,j)=\frac{1}{2\pi\sigma_b^2}
\exp\left(-\frac{i^2+j^2}{2\sigma_b^2}\right)
```

강의 코드는 먼저 앞의 공통 계수를 생략한 값을 계산한 뒤, 합이 1이 되도록 정규화한다.

```math
\widetilde w(i,j)=\exp\left(-\frac{i^2+j^2}{2\sigma_b^2}\right)
```

```math
S_w=\sum_{i,j}\widetilde w(i,j),\qquad
w(i,j)=\frac{\widetilde w(i,j)}{S_w}
```

왜 공통 계수를 생략해도 될까? $`c=1/(2\pi\sigma_b^2)`$라고 쓰면:

```math
\frac{c\widetilde w(i,j)}{\sum_{i,j}c\widetilde w(i,j)}
=\frac{c\widetilde w(i,j)}{c\sum_{i,j}\widetilde w(i,j)}
=\frac{\widetilde w(i,j)}{\sum_{i,j}\widetilde w(i,j)}
```

정규화 과정에서 공통 계수 $`c`$가 약분되기 때문이다.

**보충 계산 예시:** 세 위치의 정규화 전 가중치가 $`[1,2,1]`$이면:

```math
S_w=1+2+1=4
```

```math
w=\left[\frac14,\frac24,\frac14\right]
=\left[\frac14,\frac12,\frac14\right]
```

강의 코드는 블록의 한쪽 반경 `_nHalfBlock`을 이용해 $`\sigma_b=\texttt{\_nHalfBlock}/3.0`$으로 설정한다. 이는 **해당 구현의 선택**이다.

### 6.4 가중치를 곱해 행렬 만들기

현재 위치의 주변 이웃을 $`p_k`$라 하고, 그 이웃의 가중치를 $`w_k`$라고 쓰면:

```math
A=M_{11}=\sum_k w_k I_x(p_k)^2
```

```math
C=M_{22}=\sum_k w_k I_y(p_k)^2
```

```math
B=M_{12}=M_{21}=\sum_k w_k I_x(p_k)I_y(p_k)
```

```math
M=\begin{bmatrix}A&B\\B&C\end{bmatrix}
```

강의의 $`G(p_k-p,\sigma_b)`$가 여기서 $`w_k`$에 해당한다. 3절의 단순 합은 유도 과정을 보여주는 형태이고, 실제 알고리즘은 위와 같은 **가중 합**을 사용한다.

### 6.5 행렬부터 코너 점수까지 전체 계산

**보충 계산 예시:** 계산을 짧게 보기 위해 세 이웃만 사용하고, 가중치가 아래처럼 주어졌다고 가정한다. 실제 영상에서는 창 안의 모든 이웃을 사용한다.

| 이웃 | $`w_k`$ | $`I_x`$ | $`I_y`$ | $`w_kI_x^2`$ | $`w_kI_y^2`$ | $`w_kI_xI_y`$ |
|---|---:|---:|---:|---:|---:|---:|
| $`p_1`$ | $`1/4`$ | 2 | 0 | $`(1/4)\times4=1`$ | 0 | 0 |
| $`p_2`$ | $`1/2`$ | 0 | 2 | 0 | $`(1/2)\times4=2`$ | 0 |
| $`p_3`$ | $`1/4`$ | 2 | 2 | $`(1/4)\times4=1`$ | $`(1/4)\times4=1`$ | $`(1/4)\times4=1`$ |

**1. 각 열을 합산한다.**

```math
A=1+0+1=2,\quad C=0+2+1=3,\quad B=0+0+1=1
```

**2. 행렬을 만든다.**

```math
M=\begin{bmatrix}2&1\\1&3\end{bmatrix}
```

**3. 행렬식과 대각합을 구한다.**

```math
\det(M)=2\times3-1\times1=5
```

```math
\operatorname{tr}(M)=2+3=5
```

**4. Harris 점수를 구한다.**

```math
\begin{aligned}
R_H&=5-0.04(5)^2\\
&=5-0.04(25)\\
&=5-1=4
\end{aligned}
```

**5. Shi–Tomasi 점수가 필요하면 고유값을 구한다.**

```math
\lambda_{1,2}
=\frac{2+3\pm\sqrt{(2-3)^2+4(1)^2}}2
=\frac{5\pm\sqrt5}{2}
```

```math
R_{ST}=\frac{5-\sqrt5}{2}\approx1.382
```

$`R_H=4`$가 충분히 큰 점수인지는 주어진 임계값에 따라 판단한다.

---

## 7. Thresholding(임계값 처리)와 NMS(비최대 억제)

### 7.1 코너 점수가 커도 바로 모든 픽셀을 남기지는 않는다

![강의: 점수 계산 뒤 임계값과 NMS](12_corner_assets/harris_steps_2.png)

실제 코너 주변에서는 여러 픽셀의 코너 점수가 함께 높게 나올 수 있다. 모두 남기면 같은 코너가 여러 점으로 검출된다.

따라서:

1. Thresholding(임계값 처리): 충분히 높은 코너 점수만 후보로 남긴다.
2. NMS: Non-maxima suppression(비최대 억제): 주변보다 큰 점수의 위치를 남긴다.

### 7.2 이번 NMS는 주변 8개와 비교한다

강의 14쪽의 블록 그림은 가운데 빨간 블록의 <strong>코너 점수 $`R`$</strong>를 주변 8개의 코너 점수와 비교하는 도식이다. 블록 높이는 원본 밝기가 아니라 점수 크기를 뜻한다.

| 비교 대상 | Canny의 경계 NMS | Harris의 코너 NMS |
|---|---|---|
| 비교하는 값 | Gradient magnitude(밝기 변화의 크기) | Corner response(코너 점수) $`R`$ |
| 비교하는 위치 | Gradient 방향의 양쪽 | 주변 $`3\times3`$의 8개 이웃 |
| 목적 | 경계를 얇게 만듦 | 같은 코너 주변에서 대표 위치를 고름 |

**보충 계산 예시:** 아래 숫자는 밝기값이 아니라 코너 점수이다. 임계값은 $`T=50`$이라고 하자.

```math
\begin{bmatrix}
20&40&30\\
35&\boxed{100}&60\\
10&25&15
\end{bmatrix}
```

- 가운데 100은 $`T=50`$을 넘는다.
- 주변 최댓값 60보다도 크다.
- 따라서 가운데 위치를 코너로 남긴다.
- 주변에 120이 하나라도 있었다면, 가운데 100은 더 큰 이웃이 있으므로 제거된다.

### 7.3 강의 코드의 경계 조건 읽기

![강의: 주변 8개 이웃과 임계값을 검사하는 코드](12_corner_assets/nms_code.png)

강의 코드는 현재 점수에 대해 다음을 검사한다.

```cpp
if (현재점수 < 임계값 || 현재점수 < 어느이웃점수)
    continue;
```

- `||`: OR(또는). 조건 중 하나라도 참이면 건너뛴다.
- `continue`: 현재 픽셀 저장을 건너뛰고 다음 픽셀로 간다.
- 임계값보다 작거나, 8개 이웃 중 하나보다 작으면 제거한다.
- 남은 점은 위치와 점수를 저장한다.

> [!NOTE]
> **같은 값일 때**\
> 코드가 `<`를 사용하므로 **현재 점수가 임계값과 같거나 이웃과 같다는 이유만으로는 제거되지 않는다.** 강의 코드 그대로라면 $`R\ge T`$이고 $`R`$이 모든 이웃 이상인 점이 남을 수 있다. ‘양쪽보다 반드시 커야 하는’ Canny 예제 조건과 섞지 않는다. 문제에서 별도 조건이 주어지면 그 조건을 따른다.

### 7.4 검출 결과 그림 읽기

![강의: Harris 코너 검출 결과](12_corner_assets/corner_results.png)

강의 결과 그림의 작은 표시들을 확인한다. 물체 윤곽 전체를 선으로 표시하는 Edge detection(경계 검출)과 달리, **여러 방향의 변화가 만나는 특징적인 위치를 점으로 선택**한다. 질감이 복잡한 부분에도 코너처럼 검출되는 점이 생길 수 있다.

---

## 8. Implementation(구현): 코드와 수식 연결하기

### 8.1 저장되는 정보

강의의 `KCORNERPIXEL` 구조체는 다음 정보를 저장한다.

```cpp
struct KCORNERPIXEL
{
    unsigned short u;
    unsigned short v;
    double dR;
};
```

| 항목 | 뜻 |
|---|---|
| `u` | 가로 좌표; 강의 저장 코드에서는 열 번호 `j` |
| `v` | 세로 좌표; 강의 저장 코드에서는 행 번호 `i` |
| `dR` | 해당 위치의 Corner response(코너 점수) |

강의의 `KCorner` 클래스는 미분 커널, 미분 영상, 미분값의 제곱·곱, 코너 점수 영상, 블록 가중치 등을 보관한다.

### 8.2 코너 점수 코드 읽기

![강의: 행렬의 가중 합과 Harris 점수 코드](12_corner_assets/response_code.png)

| 코드에서 하는 일 | 수식 |
|---|---|
| 가로 미분 제곱에 가중치를 곱해 합산 | $`M_{11}=\sum wI_x^2`$ |
| 세로 미분 제곱에 가중치를 곱해 합산 | $`M_{22}=\sum wI_y^2`$ |
| 두 미분의 곱에 가중치를 곱해 합산 | $`M_{12}=\sum wI_xI_y`$ |
| `mM[1][0] = mM[0][1]` | $`M_{21}=M_{12}`$ |
| `mM.SVD(mU, vW, mV)` | 두 특이값을 계산 |
| `vW[0]*vW[1] - 0.04*SQR(vW[0]+vW[1])` | $`\lambda_1\lambda_2-0.04(\lambda_1+\lambda_2)^2`$ |

`SQR(z)`는 $`z^2`$를 뜻한다.

> [!NOTE]
> **SVD 결과를 고유값처럼 쓰는 이유**\
> 일반 행렬에서는 Singular values(특이값)와 Eigenvalues(고유값)가 다르다. 여기서 $`M=\sum wgg^T`$는 대칭이고 가중치가 0 이상이므로 고유값이 0 이상인 행렬이다. 이 경우 특이값이 고유값과 같아 강의 코드처럼 사용할 수 있다.
>
> 임의의 벡터 $`v`$에 대해 $`v^TMv=\sum w(g^Tv)^2\ge0`$이다. ‘제곱에 음수가 아닌 가중치를 곱해서 더하므로 음수가 될 수 없다’는 뜻이다.

---

## 9. Subpixel Corner Detection(서브픽셀 코너 검출)의 생각

### 9.1 왜 소수 좌표를 구할까?

픽셀 격자는 정수 위치로 나뉘지만, 실제 코너가 꼭 픽셀 중심에 있을 필요는 없다.

예를 들어 정수 좌표 $`(10,20)`$에서 코너가 검출되어도 실제 영상 구조의 교점은 $`(10.3,19.8)`$ 부근일 수 있다. 주변 밝기 변화 정보를 사용해 이 위치를 더 세밀하게 추정하는 것이 Subpixel refinement(서브픽셀 위치 보정)이다.

픽셀을 더 작게 만들거나 원영상 해상도를 높이는 과정은 아니다. **같은 영상에서 좌표를 소수까지 추정**하는 과정이다.

### 9.2 그림에서 $`p,q,\nabla I`$는 무엇일까?

![강의: 코너 위치와 주변 경계점의 수직 관계](12_corner_assets/subpixel_geometry.png)

- $`q`$: 구하고 싶은 코너 위치.
- $`p`$: 코너 주변에서 조사하는 위치.
- $`q-p`$: $`p`$에서 $`q`$로 향하는 방향 벡터.
- $`\nabla I(p)`$: $`p`$에서 밝기가 가장 빠르게 증가하는 Gradient(기울기) 벡터.

**왼쪽 그림:** $`p`$가 밝기가 균일한 영역 안에 있다. 밝기 변화가 없으면 $`\nabla I(p)\approx0`$이어서 코너 위치에 대한 정보가 거의 없다.

**오른쪽 그림:** $`p`$가 경계 위에 있다. $`p`$에서 코너 $`q`$로 가는 벡터는 경계를 따라가고, Gradient는 경계에 수직이다. 따라서 두 방향은 수직이다.

### 9.3 수직이면 왜 이 식이 0일까?

```math
\boxed{\nabla I(p)^T(q-p)=0}
```

여기서 $`T`$는 Transpose(전치)이고, 벡터의 곱은 Dot product(내적)이다.

```math
\nabla I(p)=\begin{bmatrix}I_x\\I_y\end{bmatrix},
\qquad
q-p=\begin{bmatrix}q_x-p_x\\q_y-p_y\end{bmatrix}
```

따라서 실제 계산은 다음과 같다.

```math
\nabla I(p)^T(q-p)
=I_x(q_x-p_x)+I_y(q_y-p_y)
```

**보충 계산 예시:** 세로 경계가 $`x=2`$에 있고, 경계 위의 $`p=(2,1)`$에서 코너 $`q=(2,3)`$을 향한다고 하자. Gradient가 오른쪽 방향 $`g=(5,0)`$이면:

```math
q-p=(2-2,3-1)=(0,2)
```

```math
g^T(q-p)=5\times0+0\times2=0
```

코너를 잘못 $`q=(2.5,3)`$으로 잡으면:

```math
g^T(q-p)=5(2.5-2)+0(3-1)=2.5
```

즉, 이 식은 **코너 후보가 주변 경계의 연장선에 얼마나 잘 놓이는지** 확인한다. 실제 영상에서는 잡음·곡선·근사 때문에 모든 점에서 정확히 0이 되지는 않는다.

---

## 10. Subpixel 수식 유도: 오차 최소화에서 좌표 계산까지

![강의: 서브픽셀 오차 함수와 해](12_corner_assets/subpixel_formula.png)

### 10.1 주변 점들의 오차를 제곱해서 더한다

주변 위치 $`p_i`$의 Gradient를 $`g_i=\nabla I(p_i)`$, 가우시안 가중치를 $`w_i`$라고 하자.

```math
E(q)=\sum_i w_i\left[g_i^T(q-p_i)\right]^2
```

```math
q^*=\operatorname*{argmin}_q E(q)
```

- $`g_i^T(q-p_i)`$: 해당 주변 점이 요구하는 경계 연장선에서의 오차.
- 제곱: 양수·음수 오차가 상쇄되지 않도록 한다.
- $`w_i`$: 가까운 주변 점을 더 크게 반영한다.
- $`\operatorname{argmin}`$: 가장 작은 **오차값**이 아니라, 그 오차를 만드는 <strong>좌표 $`q`$</strong>를 구한다는 뜻이다.

### 10.2 벡터식을 가로·세로 식으로 풀기

```math
q=\begin{bmatrix}u\\v\end{bmatrix},\qquad
p_i=\begin{bmatrix}x_i\\y_i\end{bmatrix},\qquad
g_i=\begin{bmatrix}\alpha_i\\\beta_i\end{bmatrix}
```

$`\alpha_i=I_x(p_i)`$, $`\beta_i=I_y(p_i)`$이다. 이제 한 점의 오차를 $`e_i`$라고 쓰면:

```math
e_i=g_i^T(q-p_i)=\alpha_i(u-x_i)+\beta_i(v-y_i)
```

```math
E(u,v)=\sum_i w_i e_i^2
```

**한 번의 보정 계산에서는 선택한 주변 점, 미분값, 가중치를 고정**하고 $`u,v`$만 바꿔 오차를 줄인다. 다음 반복에서 새 위치에 맞춰 주변 정보를 다시 계산할 수 있다.

### 10.3 $`u`$에 대해 미분하기

먼저 $`e_i`$를 $`u`$로 미분한다. $`u`$만 변하고 $`v,x_i,y_i,\alpha_i,\beta_i`$는 고정이다.

```math
\frac{\partial e_i}{\partial u}=\alpha_i
```

Chain rule(연쇄법칙)을 사용하면, 제곱의 미분은 ‘$`2e_i`$ × 안쪽 식의 미분’이다.

```math
\frac{\partial E}{\partial u}
=\sum_i 2w_i e_i\alpha_i
```

최소 오차 위치에서는 미분값을 0으로 놓는다.

```math
2\sum_i w_i\alpha_i
\left[\alpha_i(u-x_i)+\beta_i(v-y_i)\right]=0
```

2를 나누고 괄호를 전개한다.

```math
\sum_i w_i
\left[\alpha_i^2u-\alpha_i^2x_i+\alpha_i\beta_i v-\alpha_i\beta_i y_i\right]=0
```

좌표 $`u,v`$가 들어 있는 항은 왼쪽, 알려진 값들은 오른쪽으로 옮긴다.

```math
\boxed{
\left(\sum_iw_i\alpha_i^2\right)u
+\left(\sum_iw_i\alpha_i\beta_i\right)v
=\sum_iw_i\left(\alpha_i^2x_i+\alpha_i\beta_i y_i\right)
}
```

### 10.4 $`v`$에 대해 미분하기

이번에는 $`v`$만 변하므로:

```math
\frac{\partial e_i}{\partial v}=\beta_i
```

```math
\frac{\partial E}{\partial v}
=2\sum_iw_i e_i\beta_i=0
```

안쪽 식을 대입하고 전개한다.

```math
\sum_iw_i\beta_i
\left[\alpha_i(u-x_i)+\beta_i(v-y_i)\right]=0
```

```math
\sum_iw_i
\left[\alpha_i\beta_i u-\alpha_i\beta_i x_i+\beta_i^2v-\beta_i^2y_i\right]=0
```

알려진 값들을 오른쪽으로 옮기면:

```math
\boxed{
\left(\sum_iw_i\alpha_i\beta_i\right)u
+\left(\sum_iw_i\beta_i^2\right)v
=\sum_iw_i\left(\alpha_i\beta_i x_i+\beta_i^2y_i\right)
}
```

### 10.5 두 식을 하나의 행렬식으로 묶기

계수를 다음과 같이 이름 붙인다.

```math
A_s=\sum_iw_i\alpha_i^2,\quad
B_s=\sum_iw_i\alpha_i\beta_i,\quad
C_s=\sum_iw_i\beta_i^2
```

```math
b_x=\sum_iw_i(\alpha_i^2x_i+\alpha_i\beta_i y_i)
```

```math
b_y=\sum_iw_i(\alpha_i\beta_i x_i+\beta_i^2y_i)
```

すると 10.3, 10.4의 두 식은 다음과 같다.

```math
A_su+B_sv=b_x,\qquad B_su+C_sv=b_y
```

```math
\underbrace{\begin{bmatrix}A_s&B_s\\B_s&C_s\end{bmatrix}}_{H}
\underbrace{\begin{bmatrix}u\\v\end{bmatrix}}_q
=\underbrace{\begin{bmatrix}b_x\\b_y\end{bmatrix}}_b
```

즉:

```math
Hq=b
```

벡터로 쓰면 강의의 식과 같다.

```math
H=\sum_iw_i g_i g_i^T,\qquad
b=\sum_iw_i g_i g_i^Tp_i
```

```math
\boxed{q=H^{-1}b}
```

> [!IMPORTANT]
> **강의의 $`G`$와 구분**\
> 강의 27쪽에서는 이 행렬을 <strong>$`G`$</strong>라고 쓴다. 앞부분의 Gaussian kernel(가우시안 커널) $`G`$와 다른 대상이다. 혼동을 줄이려고 여기서는 행렬을 <strong>$`H`$</strong>라고 표기했다.
>
> $`H^{-1}`$는 Inverse matrix(역행렬)이며, ‘행렬의 각 숫자를 각각 역수로 바꾼다’는 뜻이 아니다.

### 10.6 $`2\times2`$ 역행렬로 좌표 계산하기

```math
H=\begin{bmatrix}A_s&B_s\\B_s&C_s\end{bmatrix}
```

```math
d=\det(H)=A_sC_s-B_s^2
```

$`d\neq0`$일 때 역행렬은:

```math
H^{-1}=\frac1d\begin{bmatrix}C_s&-B_s\\-B_s&A_s\end{bmatrix}
```

따라서:

```math
\begin{bmatrix}u\\v\end{bmatrix}
=\frac1d
\begin{bmatrix}C_s&-B_s\\-B_s&A_s\end{bmatrix}
\begin{bmatrix}b_x\\b_y\end{bmatrix}
```

```math
\boxed{u=\frac{C_sb_x-B_sb_y}{d},\qquad
v=\frac{-B_sb_x+A_sb_y}{d}}
```

한 방향의 경계 정보만 있으면 다른 방향의 위치는 결정하기 어렵고, 행렬식이 0이 될 수 있다. 두 방향의 정보가 있는 코너가 위치 보정에 유리한 이유와 연결된다. $`d=0`$이면 위 역행렬 식을 사용할 수 없다.

### 10.7 서브픽셀 좌표까지 계산하는 예시

**보충 계산 예시:** 세 주변 점과 Gradient가 다음처럼 주어졌다고 하자. 계산을 쉽게 보기 위해 가중치는 모두 1로 둔다. 이 예시는 가우시안 가중치 생성 과정을 대신하는 것이 아니라, 주어진 $`w_i`$로 좌표를 계산하는 연습이다. 모두 $`1/3`$로 바꿔도 $`H,b`$가 함께 $`1/3`$배가 되어 최종 좌표는 같다.

| 주변 점 $`p_i`$ | Gradient $`g_i`$ | $`w_i`$ |
|---|---|---:|
| $`p_1=(2.4,1)`$ | $`(1,0)`$ | 1 |
| $`p_2=(4,3.2)`$ | $`(0,1)`$ | 1 |
| $`p_3=(1.4,4.2)`$ | $`(1,1)`$ | 1 |

**1. 각 $`g_i g_i^T`$를 계산한다.**

```math
g_1g_1^T=\begin{bmatrix}1\\0\end{bmatrix}\begin{bmatrix}1&0\end{bmatrix}
=\begin{bmatrix}1&0\\0&0\end{bmatrix}
```

```math
g_2g_2^T=\begin{bmatrix}0\\1\end{bmatrix}\begin{bmatrix}0&1\end{bmatrix}
=\begin{bmatrix}0&0\\0&1\end{bmatrix}
```

```math
g_3g_3^T=\begin{bmatrix}1\\1\end{bmatrix}\begin{bmatrix}1&1\end{bmatrix}
=\begin{bmatrix}1&1\\1&1\end{bmatrix}
```

**2. 더해서 $`H`$를 만든다.**

```math
H=\begin{bmatrix}1&0\\0&0\end{bmatrix}
+\begin{bmatrix}0&0\\0&1\end{bmatrix}
+\begin{bmatrix}1&1\\1&1\end{bmatrix}
=\begin{bmatrix}2&1\\1&2\end{bmatrix}
```

**3. 각 행렬에 해당 위치를 곱해서 $`b`$를 만든다.**

```math
g_1g_1^Tp_1
=\begin{bmatrix}1&0\\0&0\end{bmatrix}\begin{bmatrix}2.4\\1\end{bmatrix}
=\begin{bmatrix}2.4\\0\end{bmatrix}
```

```math
g_2g_2^Tp_2
=\begin{bmatrix}0&0\\0&1\end{bmatrix}\begin{bmatrix}4\\3.2\end{bmatrix}
=\begin{bmatrix}0\\3.2\end{bmatrix}
```

```math
g_3g_3^Tp_3
=\begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}1.4\\4.2\end{bmatrix}
=\begin{bmatrix}1.4+4.2\\1.4+4.2\end{bmatrix}
=\begin{bmatrix}5.6\\5.6\end{bmatrix}
```

```math
b=\begin{bmatrix}2.4+0+5.6\\0+3.2+5.6\end{bmatrix}
=\begin{bmatrix}8\\8.8\end{bmatrix}
```

**4. 역행렬을 계산한다.**

```math
d=2\times2-1\times1=3
```

```math
H^{-1}=\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}
```

**5. $`q=H^{-1}b`$를 계산한다.**

```math
\begin{aligned}
q
&=\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}\begin{bmatrix}8\\8.8\end{bmatrix}\\[4pt]
&=\frac13\begin{bmatrix}2(8)-8.8\\-8+2(8.8)\end{bmatrix}\\[4pt]
&=\frac13\begin{bmatrix}7.2\\9.6\end{bmatrix}\\[4pt]
&=\begin{bmatrix}2.4\\3.2\end{bmatrix}
\end{aligned}
```

코너 위치는 $`\boxed{q=(2.4,3.2)}`$로 추정된다.

**6. 주변 조건에 맞는지 확인한다.**

```math
g_1^T(q-p_1)=(1,0)\cdot(0,2.2)=0
```

```math
g_2^T(q-p_2)=(0,1)\cdot(-1.6,0)=0
```

```math
g_3^T(q-p_3)=(1,1)\cdot(1,-1)=1-1=0
```

이 예시는 세 주변 조건을 정확히 만족하도록 구성되어 오차가 0이다. 실제 영상에서는 보통 모든 오차가 동시에 0이 되지 않아 **제곱 오차 합이 가장 작은 위치**를 구한다.

### 10.8 왜 반복 계산할까?

![강의: 반복해서 코너 위치 보정하기](12_corner_assets/subpixel_iteration.png)

코너 위치를 바꾸면 주변 영역 $`N(q)`$와 가중치도 달라질 수 있다. 따라서 새 위치에서 다시 계산한다.

1. 정수 위치의 코너 후보를 초기값 $`q_0`$로 둔다.
2. 현재 $`q_k`$ 주변에서 $`H,b`$를 계산한다.
3. $`q_{k+1}=H^{-1}b`$로 새 위치를 구한다.
4. 이동 거리가 $`\varepsilon`$보다 작으면 종료한다.
5. 그렇지 않으면 반복하되, 정해진 최대 반복 횟수에서 멈춘다.

종료 조건의 의미는 다음과 같다.

```math
\|q_{k+1}-q_k\|
=\sqrt{(u_{k+1}-u_k)^2+(v_{k+1}-v_k)^2}<\varepsilon
```

**보충 계산 예시:** $`q_k=(2.4,3.2)`$, $`q_{k+1}=(2.43,3.24)`$이면:

```math
\|q_{k+1}-q_k\|
=\sqrt{0.03^2+0.04^2}
=\sqrt{0.0009+0.0016}
=\sqrt{0.0025}=0.05
```

$`\varepsilon=0.1`$이면 $`0.05<0.1`$이므로 충분히 변화가 작아졌다고 보고 종료한다.

---
