# 09. Edge Extraction(에지 검출)

## 0. 전체 흐름 먼저 보기

1. <strong>Edge(에지)</strong>는 영상에서 밝기 또는 색이 급격히 변하는 경계이다. 예를 들어 어두운 배경과 밝은 물체가 만나는 곳에서 에지가 나타난다.

2. <strong>First derivative(1차 미분)</strong>는 위치에 따라 밝기가 얼마나 빠르게 변하는지 나타낸다. 2차원 영상에서는 가로 방향 변화량과 세로 방향 변화량을 합쳐 <strong>Gradient(기울기)</strong>를 구한다.

3. <strong>Gradient magnitude(기울기 크기)</strong>가 클수록 밝기 변화가 크므로 에지일 가능성이 높다. <strong>Gradient orientation(기울기 방향)</strong>은 밝기가 가장 빠르게 증가하는 방향을 가리킨다. 따라서 에지는 보통 기울기 방향에 수직이다.

4. <strong>Second derivative(2차 미분)</strong>를 이용하면 <strong>Zero-crossing(0 교차)</strong>으로 에지 위치를 찾을 수 있다. 어두운 곳에서 밝은 곳으로 넘어가는 경계를 따라 밝기값을 살펴보면, 경계 중심에서는 밝기가 가장 빠르게 변한다. 이때 1차 미분은 최대가 되고, 2차 미분은 양수에서 음수로 바뀌며 0을 지난다. 밝은 곳에서 어두운 곳으로 넘어가는 경계에서는 부호가 반대로 바뀔 수 있다. 즉, 0 교차는 단순히 값이 0인 곳이 아니라 **주변에서 2차 미분의 부호가 바뀌는 곳**을 뜻한다.

5. 미분은 작은 밝기 변화인 <strong>Noise(잡음)</strong>에도 민감하다. 따라서 먼저 <strong>Gaussian smoothing(가우시안 평활화)</strong>으로 영상을 부드럽게 한 다음 미분한다. 가우시안과 1차 미분을 결합한 방법은 기울기로 에지를 찾고, <strong>LoG(Laplacian of Gaussian, 가우시안의 라플라시안)</strong>는 2차 미분 결과의 0 교차로 에지를 찾는다.

> [!TIP]
> **정말 짧게 외우면**\
> **에지 = 밝기가 빠르게 변하는 경계**\
> **1차 미분의 크기 = 경계에서 큰 값(Peak)**\
> **2차 미분 = 경계 근처에서 부호가 바뀜(Zero-crossing)**\
> **가우시안 평활화 = 미분 전에 잡음의 영향을 줄이는 과정**

---

## 1. Edge(에지)란?

Edge(에지)는 영상에서 Intensity(밝기)가 짧은 거리 안에서 큰 폭으로 변하는 위치다. 2차원 픽셀 집합을 에지로 바꾸면 주요 경계만 곡선 형태로 남아, 원본 픽셀보다 더 Compact(압축된) 표현이 된다.

![](09_edge_assets/01_edges_example.png)

강의자료의 예시에서 사람, 꽃, 옷, 배경의 세부 무늬가 에지 곡선으로 나타난다. 에지 영상은 물체의 전체 색을 보존하지는 않지만, 형상과 경계에 관한 Salient feature(핵심 특징)를 남긴다.

### 1.1 에지가 생기는 네 가지 이유

![](09_edge_assets/02_edge_causes.png)

| 원인 | English(한국어) | 쉽게 생각하기 |
|---|---|---|
| 표면 방향의 급격한 변화 | Surface normal discontinuity(표면 법선 불연속) | 건물 모서리처럼 표면의 방향이 바뀌는 곳 |
| 깊이의 급격한 변화 | Depth discontinuity(깊이 불연속) | 앞의 물체와 멀리 있는 배경이 만나는 곳 |
| 표면 색의 변화 | Surface color discontinuity(표면 색 불연속) | 같은 평면에서도 색이 달라지는 무늬·글자 |
| 조명의 변화 | Illumination discontinuity(조명 불연속) | 그림자의 경계나 광원으로 생긴 밝기 차이 |

> [!WARNING]
> **해석할 때 주의**\
> 강한 Edge(에지)가 항상 실제 물체의 외곽은 아니다. 그림자 또는 무늬도 밝기를 크게 바꾸기 때문에 에지로 검출된다.

---

## 2. Good Edge Operator(좋은 에지 연산자)

![](09_edge_assets/03_good_edge_operator.png)

강의자료에서 좋은 에지 연산자의 출력과 성능 기준을 다음과 같이 정리한다.

| 항목 | 의미 |
|---|---|
| Edge magnitude(에지 크기) | 그 위치에서 밝기 변화가 얼마나 강한지 |
| Edge orientation(에지 방향) | 경계와 관련된 방향 정보 |
| High detection rate(높은 검출률) | 실제 에지를 놓치지 않음 |
| Good localization(좋은 위치 정확도) | 검출된 선이 실제 경계 위치에 가까움 |

디지털 영상은 연속적인 값이 아니라 Pixel(픽셀) 단위의 Discrete data(이산 데이터)이며, 픽셀값에는 작은 Noise(잡음)가 포함될 수 있다.

필터의 크기가 너무 작으면 주변 픽셀을 조금만 확인하기 때문에 작은 잡음도 Edge(에지)로 잘못 검출할 수 있다. 반대로 큰 필터는 더 넓은 영역을 함께 확인하므로 잡음의 영향을 줄이고 실제 에지를 더 안정적으로 검출할 수 있다.

하지만 큰 필터를 사용하면 여러 픽셀의 밝기가 함께 섞이면서 경계가 넓고 흐릿해진다. 따라서 검출된 에지가 실제 경계보다 두껍게 나타나거나 위치가 조금 달라져 Localization(위치 정확도)이 낮아질 수 있다.

즉, **필터가 커지면 잡음에는 강해져 Detection(검출)이 안정적이지만, 정확한 경계 위치를 찾는 성능은 낮아질 수 있다.**

> [!NOTE]
> **핵심 관계**\
> 필터 크기가 커질 때의 변화는 다음과 같다.
>
> ```math
> \text{큰 필터}
> \quad \Rightarrow \quad
> \text{잡음 감소 · 검출 안정}
> \quad \Rightarrow \quad
> \text{경계 흐림 · 위치 정확도 감소}
> ```

---

## 3. 미분을 이미지에 적용하는 이유

### 3.1 First derivative(1차 미분)의 의미

1차 미분은 **위치가 조금 바뀌었을 때 밝기가 얼마나 바뀌는지**를 나타낸다.

- 일정한 밝기 구간: 밝기 변화가 없으므로 미분값은 0에 가깝다.
- 밝기가 증가하는 경계: 미분값이 큰 양수가 된다.
- 밝기가 감소하는 경계: 미분값이 큰 음수가 된다.

따라서 양수와 음수의 부호는 변화 방향을, 절댓값은 변화 강도를 알려 준다.

### 3.2 Gradient(그래디언트)

2차원 영상 $`I(x,y)`$는 $`x`$방향과 $`y`$방향으로 모두 변할 수 있다. 두 방향의 1차 편미분을 벡터로 모은 것이 Gradient이다.

```math
\nabla I
=
\left(
\frac{\partial I}{\partial x},
\frac{\partial I}{\partial y}
\right)
=
(I_x,I_y)
```

![](09_edge_assets/04_gradient.png)

#### Gradient magnitude(기울기 크기)

```math
\|\nabla I\|
=
\sqrt{I_x^2+I_y^2}
```

$`I_x`$ 또는 $`I_y`$의 부호와 관계없이 전체 변화량을 하나의 양수로 표현한다. 크기가 클수록 강한 에지다.

#### Gradient orientation(기울기 방향)

Gradient orientation(기울기 방향)은 밝기가 가장 빠르게 증가하는 방향을 나타낸다.

강의자료에서는 다음 공식으로 계산한다.

```math
\theta
=
\tan^{-1}
\left(
\frac{I_y}{I_x}
\right)
=
\tan^{-1}
\left(
\frac{\frac{\partial I}{\partial y}}
{\frac{\partial I}{\partial x}}
\right)
```

- $`I_x=\dfrac{\partial I}{\partial x}`$: $`x`$ 방향의 밝기 변화량
- $`I_y=\dfrac{\partial I}{\partial y}`$: $`y`$ 방향의 밝기 변화량
- $`\theta`$: $`x`$축을 기준으로 측정한 Gradient direction(기울기 방향)

> [!IMPORTANT]
> **Gradient 방향과 에지 방향**\
> Gradient는 밝기가 가장 빠르게 변하는 방향이며, Edge(에지)에 수직인 Edge normal(에지 법선) 방향이다.
>
> 따라서 에지 선 자체의 방향은 Gradient 방향에 $`90^\circ`$를 더한 방향이다.
>
> ```math
> \theta_{\text{edge}}
> =
> \theta
> +
> 90^\circ
> ```

> [!NOTE]
> **참고 사항**
>
> 실제 프로그램에서는 $`I_x=0`$인 경우와 각도가 속한 Quadrant(사분면)를 정확하게 구분하기 위해 다음과 같이 `atan2`를 많이 사용한다.
>
> ```math
> \theta
> =
> \operatorname{atan2}(I_y,I_x)
> ```

#### 짧은 수치 예시

$`I_x=3`$, $`I_y=4`$라면

```math
\|\nabla I\|
=
\sqrt{3^2+4^2}
=
5
```

```math
\theta
=
\operatorname{atan2}(4,3)
\approx
53.13^\circ
```

즉, 에지 강도는 5이고 Gradient는 $`x`$ 축에서 약 $`53.13^\circ`$ 방향이다.

---

## 4. Laplacian(라플라시안) - 2차 미분

Laplacian은 $`x`$ 방향과 $`y`$ 방향의 2차 미분을 더한 Scalar(스칼라) 값이다.

```math
\nabla^2 I
=
\frac{\partial^2 I}{\partial x^2}
+
\frac{\partial^2 I}{\partial y^2}
```

![](09_edge_assets/05_laplacian.png)

### 그래프 해석

위 그래프는 원본 밝기값을 1차, 2차 미분했을 때 Edge(에지)가 어떻게 나타나는지 보여준다.

- **왼쪽 \(I(x)\)**: 어두운 영역에서 밝은 영역으로 밝기값이 급격히 증가한다. 이 변화 지점이 Edge(에지)이다.
- **가운데 \(\dfrac{\partial I}{\partial x}\)**: 밝기가 가장 빠르게 변하는 경계에서 Peak(피크, 최댓값)가 나타난다.
- **오른쪽 \(\dfrac{\partial^2 I}{\partial x^2}\)**: 경계 앞에서는 양수, 경계 뒤에서는 음수가 되며 그 사이에서 \(0\)을 통과한다. 이 지점을 Zero-crossing(영 교차)이라고 한다.

즉, 같은 경계를 서로 다른 방법으로 찾는다.

```math
\boxed{
\text{1차 미분: Peak를 찾음}
\qquad
\text{2차 미분: Zero-crossing을 찾음}
}
```

1차 미분 그래프의 Peak에서는 기울기가 증가에서 감소로 바뀐다. 따라서 이를 다시 미분한 2차 미분값은 그 위치에서 \(0\)이 되며 부호가 바뀐다.

Laplacian(라플라시안)은 이러한 2차 미분을 \(x\), \(y\) 방향에 대해 계산한 뒤 더한 것이다.

```math
\nabla^2 I
=
\frac{\partial^2 I}{\partial x^2}
+
\frac{\partial^2 I}{\partial y^2}
```

> [!NOTE]
> **핵심**\
> 원본 영상의 Edge는 **1차 미분에서는 Peak**, **2차 미분에서는 Zero-crossing**으로 나타난다.

### 4.1 1차 미분과 2차 미분의 차이

| 신호의 형태 | 경계에서 나타나는 특징 |
|---|---|
| 원본 밝기 $`I(x)`$ | 어두운 값에서 밝은 값으로 증가 |
| 1차 미분 $`I'(x)`$ | 경계에서 Peak(피크, 최댓값) |
| 2차 미분 $`I''(x)`$ | 경계 앞뒤에서 부호가 바뀌며 0을 통과 |

2차 미분을 사용할 때는 응답의 크기 자체보다 <strong>Zero-crossing(0 교차)</strong>이 어디에서 발생하는지를 본다.

> [!NOTE]
> **방향 정보**\
> Gradient는 $`(I_x,I_y)`$ 두 성분이 있어 방향을 구할 수 있다. Laplacian은 두 2차 미분의 합인 하나의 값이므로, Laplacian 값만으로는 에지 방향을 바로 구할 수 없다.

---

## 5. Discrete Edge Operator(이산 에지 연산자)

디지털 영상에는 연속적인 곡선이 아니라 정수 좌표의 픽셀만 있다. 따라서 미분을 이웃 픽셀간의 차이인 Finite difference(유한 차분)로 근사한다.

### 5.1 2×2 1차 미분 근사

![](09_edge_assets/06_discrete_first_derivative.png)

### 왜 $`2 \times 2`$ 마스크를 사용하는가?

영상의 미분은 서로 이웃한 픽셀의 밝기 차이로 근사한다.

- $`x`$ 방향 미분: 오른쪽 픽셀값에서 왼쪽 픽셀값을 뺀다.
- $`y`$ 방향 미분: 아래쪽 픽셀값에서 위쪽 픽셀값을 뺀다.

한 줄의 픽셀만 사용해도 한 방향의 밝기 차이는 구할 수 있다. 그러나 $`x`$ 방향과 $`y`$ 방향의 변화를 같은 위치에서 함께 계산하려면 다음과 같은 네 픽셀이 필요하다.

```math
\begin{bmatrix}
I_{i,j} & I_{i,j+1}\\
I_{i+1,j} & I_{i+1,j+1}
\end{bmatrix}
```

#### $`x`$ 방향 미분

위쪽 행과 아래쪽 행에서 각각 **오른쪽 값에서 왼쪽 값을 빼고**, 두 결과의 평균을 구한다.

```math
\begin{aligned}
I_x
&\approx
\frac{1}{2\varepsilon}
\left[
\left(I_{i,j+1}-I_{i,j}\right)
+
\left(I_{i+1,j+1}-I_{i+1,j}\right)
\right]\\[6pt]
&=
\frac{1}{2\varepsilon}
\begin{bmatrix}
-1 & 1\\
-1 & 1
\end{bmatrix}
\end{aligned}
```

#### $`y`$ 방향 미분

왼쪽 열과 오른쪽 열에서 각각 **아래쪽 값에서 위쪽 값을 빼고**, 두 결과의 평균을 구한다.

```math
\begin{aligned}
I_y
&\approx
\frac{1}{2\varepsilon}
\left[
\left(I_{i+1,j}-I_{i,j}\right)
+
\left(I_{i+1,j+1}-I_{i,j+1}\right)
\right]\\[6pt]
&=
\frac{1}{2\varepsilon}
\begin{bmatrix}
-1 & -1\\
1 & 1
\end{bmatrix}
\end{aligned}
```

여기서 $`\varepsilon`$은 Pixel spacing(픽셀 사이의 간격)이다. 일반적으로 픽셀 간격을 $`1`$로 두면 $`\varepsilon=1`$이 된다.

> [!NOTE]
> **왜 $`2 \times 2`$인가?**\
> $`x`$ 방향과 $`y`$ 방향의 밝기 변화를 동일한 네 픽셀 영역에서 계산하고, 각 방향에서 구한 두 개의 차이를 평균하기 때문이다.
>
> ```math
> \boxed{
> 2 \times 2
> =
> x\text{ 방향 차이}
> +
> y\text{ 방향 차이}
> +
> \text{평균}
> }
> ```

### 5.2 이산 Laplacian

Laplacian(라플라시안)은 $`x`$, $`y`$ 방향의 2차 미분을 더한 값이다.

```math
\nabla^2 I
=
\frac{\partial^2 I}{\partial x^2}
+
\frac{\partial^2 I}{\partial y^2}
```

2차 미분은 **중심 픽셀 양쪽에서 구한 기울기의 차이**이다.

#### $`x`$ 방향 2차 미분

$`x`$ 방향에서는 중심에서 오른쪽으로의 기울기와 왼쪽에서 중심으로의 기울기를 뺀다.

```math
\begin{aligned}
\frac{\partial^2 I}{\partial x^2}
&\approx
\frac{1}{\varepsilon}
\left[
\frac{I_{i,j+1}-I_{i,j}}{\varepsilon}
-
\frac{I_{i,j}-I_{i,j-1}}{\varepsilon}
\right]\\[4pt]
&=
\frac{
I_{i,j+1}
-2I_{i,j}
+I_{i,j-1}
}{\varepsilon^2}
\end{aligned}
```

중심값 $`I_{i,j}`$를 두 번 빼므로 중심값의 계수는 $`-2`$가 된다.

#### $`y`$ 방향 2차 미분

$`y`$ 방향에서는 중심에서 아래쪽으로의 기울기와 위쪽에서 중심으로의 기울기를 뺀다.

```math
\begin{aligned}
\frac{\partial^2 I}{\partial y^2}
&\approx
\frac{1}{\varepsilon}
\left[
\frac{I_{i+1,j}-I_{i,j}}{\varepsilon}
-
\frac{I_{i,j}-I_{i-1,j}}{\varepsilon}
\right]\\[4pt]
&=
\frac{
I_{i+1,j}
-2I_{i,j}
+I_{i-1,j}
}{\varepsilon^2}
\end{aligned}
```

$`y`$ 방향에서도 중심값을 두 번 빼므로 중심값의 계수는 $`-2`$가 된다.

#### 두 방향의 결과 합치기

$`x`$, $`y`$ 방향의 2차 미분을 더하면 다음과 같다.

```math
\begin{aligned}
\nabla^2 I
&=
\frac{\partial^2 I}{\partial x^2}
+
\frac{\partial^2 I}{\partial y^2}\\[4pt]
&\approx
\frac{
I_{i,j+1}
+
I_{i,j-1}
+
I_{i+1,j}
+
I_{i-1,j}
-
4I_{i,j}
}{\varepsilon^2}
\end{aligned}
```

중심값의 계수 $`-4`$는 $`x`$ 방향의 $`-2`$와 $`y`$ 방향의 $`-2`$를 더한 결과이다.

```math
\boxed{
-2I_{i,j}
-2I_{i,j}
=
-4I_{i,j}
}
```

따라서 Laplacian은 **상·하·좌·우 픽셀의 합에서 중심 픽셀값의 4배를 빼는 연산**이다.

![](09_edge_assets/07_discrete_laplacian.png)

픽셀 간격을 $`\varepsilon=1`$로 두면 4-neighbor Laplacian mask(4-이웃 라플라시안 마스크)는 다음과 같다.

```math
\begin{bmatrix}
0&1&0\\
1&-4&1\\
0&1&0
\end{bmatrix}
```

즉, 실제 계산은 **상·하·좌·우의 합에서 중심값의 4배를 빼는 것**이다.

```math
\boxed{
\nabla^2 I
=
\text{상하좌우의 합}
-
4(\text{중심값})
}
```

마스크 계수의 합은 $`0`$이므로 모든 픽셀값이 같은 Flat region(평탄한 영역)의 출력은 $`0`$이 된다.

#### 짧은 계산 예시

중심값이 $`10`$이고 상·하·좌·우가 각각 $`10,30,10,30`$이면

```math
\nabla^2 I
=
10+30+10+30-4(10)
=
40
```

> [!NOTE]
> **핵심**\
> $`x`$ 방향에서 중심값을 두 번 빼고, $`y`$ 방향에서도 두 번 빼므로 Laplacian 마스크의 중심 계수는 $`-4`$가 된다.

---

## 6. Prewitt, Sobel, Roberts Operator

### 6.1 Prewitt operator(프리윗 연산자)

![](09_edge_assets/08_prewitt.png)

Prewitt operator(프리윗 연산자)는 두 개의 Kernel(커널)을 사용하여 **좌우 밝기 변화**와 **상하 밝기 변화**를 각각 계산한다.

```math
S_x=
\begin{bmatrix}
-1 & 0 & 1\\
-1 & 0 & 1\\
-1 & 0 & 1
\end{bmatrix},
\qquad
S_y=
\begin{bmatrix}
-1 & -1 & -1\\
0 & 0 & 0\\
1 & 1 & 1
\end{bmatrix}
```

#### $`S_x`$: 좌우 밝기 변화 계산

$`S_x`$는 **오른쪽 픽셀의 밝기 합에서 왼쪽 픽셀의 밝기 합을 빼는 연산자**이다.

```math
G_x
=
\text{오른쪽 밝기 합}
-
\text{왼쪽 밝기 합}
```

따라서 왼쪽과 오른쪽의 밝기 차이가 클수록 $`|G_x|`$가 크게 나온다.\
밝기가 좌우로 변하는 지점의 경계선은 위아래 방향으로 놓이므로, $`S_x`$는 <strong>Vertical edge(세로 에지)</strong>에 크게 반응한다.

#### $`S_y`$: 상하 밝기 변화 계산

$`S_y`$는 **아래쪽 픽셀의 밝기 합에서 위쪽 픽셀의 밝기 합을 빼는 연산자**이다.

```math
G_y
=
\text{아래쪽 밝기 합}
-
\text{위쪽 밝기 합}
```

따라서 위쪽과 아래쪽의 밝기 차이가 클수록 $`|G_y|`$가 크게 나온다.\
밝기가 상하로 변하는 지점의 경계선은 좌우 방향으로 놓이므로, $`S_y`$는 <strong>Horizontal edge(가로 에지)</strong>에 크게 반응한다.

> [!IMPORTANT]
> **핵심**\
> 커널의 이름 $`x`$, $`y`$는 **에지의 방향이 아니라 밝기를 검사하는 방향**을 의미한다.
>
> ```math
> S_x:\text{ 좌우 밝기 변화}\rightarrow\text{ Vertical edge(세로 에지)}
> ```
>
> ```math
> S_y:\text{ 상하 밝기 변화}\rightarrow\text{ Horizontal edge(가로 에지)}
> ```

계산 결과의 **절댓값이 클수록 강한 에지**이며, 부호는 어두운 영역에서 밝은 영역으로 변하는 방향을 나타낸다.

### 6.2 Sobel operator(소벨 연산자)

![](09_edge_assets/09_sobel.png)

Sobel operator(소벨 연산자)는 주변 픽셀의 밝기를 이용하여 **좌우 방향과 상하 방향의 밝기 변화량**을 구한다.

```math
S_x=
\frac{1}{8}
\begin{bmatrix}
-1 & 0 & 1\\
-2 & 0 & 2\\
-1 & 0 & 1
\end{bmatrix},
\qquad
S_y=
\frac{1}{8}
\begin{bmatrix}
-1 & -2 & -1\\
0 & 0 & 0\\
1 & 2 & 1
\end{bmatrix}
```

#### $`S_x`$: 좌우 밝기 변화 계산

$`S_x`$에서 음수는 왼쪽 픽셀, 양수는 오른쪽 픽셀에 곱해진다. 따라서 실제 계산은 다음과 같다.

```math
G_x
=
\frac{1}{8}
\left(
\text{오른쪽 밝기의 가중합}
-
\text{왼쪽 밝기의 가중합}
\right)
```

가운데 행에는 $`2`$의 가중치를 주기 때문에, 현재 픽셀과 같은 높이에 있는 좌우 픽셀을 더 중요하게 사용한다.

왼쪽과 오른쪽의 밝기 차이가 크면 $`|G_x|`$가 크게 나온다. 밝기는 좌우 방향으로 변하지만, 그 경계선 자체는 세로로 놓이므로 $`S_x`$는 <strong>Vertical edge(세로 에지)</strong>를 검출한다.

#### $`S_y`$: 상하 밝기 변화 계산

$`S_y`$에서 음수는 위쪽 픽셀, 양수는 아래쪽 픽셀에 곱해진다. 따라서 실제 계산은 다음과 같다.

```math
G_y
=
\frac{1}{8}
\left(
\text{아래쪽 밝기의 가중합}
-
\text{위쪽 밝기의 가중합}
\right)
```

가운데 열에는 $`2`$의 가중치를 주기 때문에, 현재 픽셀과 같은 좌우 위치에 있는 위아래 픽셀을 더 중요하게 사용한다.

위쪽과 아래쪽의 밝기 차이가 크면 $`|G_y|`$가 크게 나온다. 밝기는 상하 방향으로 변하지만, 그 경계선 자체는 가로로 놓이므로 $`S_y`$는 <strong>Horizontal edge(가로 에지)</strong>를 검출한다.

#### Prewitt와 Sobel의 차이

Prewitt operator(프리윗 연산자)는 주변 픽셀에 모두 같은 가중치를 사용한다. 반면 Sobel operator(소벨 연산자)는 중심과 가까운 행 또는 열에 $`2`$의 가중치를 주어 더 중요하게 사용한다.

따라서 Sobel은 밝기 변화를 계산하면서 주변 밝기를 조금 더 부드럽게 합치므로, Prewitt보다 Noise(잡음)의 영향을 적게 받는 Gradient(기울기)를 구할 수 있다.

수식 앞의 $`\frac{1}{8}`$은 계산 결과의 크기를 조절하는 Normalization factor(정규화 계수)이다. 모든 결과에 동일하게 곱해지므로 에지의 위치는 바뀌지 않는다.

> [!IMPORTANT]
> **핵심**\
> $`S_x`$와 $`S_y`$의 아래 첨자는 **에지선의 방향이 아니라 밝기를 검사하는 방향**을 의미한다.
>
> ```math
> S_x:\text{ 좌우 밝기 변화}\rightarrow\text{ Vertical edge(세로 에지)}
> ```
>
> ```math
> S_y:\text{ 상하 밝기 변화}\rightarrow\text{ Horizontal edge(가로 에지)}
> ```
>
> Sobel의 숫자 $`2`$는 중심과 가까운 픽셀을 더 중요하게 사용하기 위한 가중치이다.

### 6.3 Sobel 짧은 계산 예시

```math
I
=
\begin{bmatrix}
10&10&100\\
10&10&100\\
10&10&100
\end{bmatrix}
```

강의자료의 $`1/8`$ Sobel mask를 사용하면

```math
G_x
=
\frac{(-10+100)+(-20+200)+(-10+100)}{8}
=
45
```

모든 행이 같으므로 상하 변화는 없어

```math
G_y=0
```

이다. 그러므로 $`\|\nabla I\|=45`$, $`\theta=0^\circ`$이다. 실제 경계선은 세로이지만 Gradient는 왼쪽에서 오른쪽으로 향한다.

### 6.4 Roberts operator(로버츠 연산자)와 필터 크기

![](09_edge_assets/10_operator_comparison.png)

강의자료에서 Roberts 2×2, Sobel 3×3, Sobel 5×5를 비교한다.

| 연산자 | 일반적인 특성 |
|---|---|
| Roberts 2×2 | 반응 범위가 작아 Localization이 좋지만 Noise에 민감하고 Detection이 불안정할 수 있음 |
| Sobel 3×3 | 위치 정확도와 잡음 안정성 사이의 중간 선택 |
| Sobel 5×5 | 더 넓은 이웃을 사용하여 Detection은 안정적이지만 Edge 반응이 넓어져 Localization이 나빠질 수 있음 |

> [!NOTE]
> **크기에 따른 Trade-off(상충 관계)**
> <strong>Mask size(마스크 크기)</strong>는 한 번의 연산에 사용하는 주변 픽셀의 범위를 의미한다.
>
> - 작은 마스크: 에지 위치를 정밀하게 찾지만 Noise(잡음)에 민감하다.
> - 큰 마스크: 잡음의 영향을 덜 받아 Detection(검출)은 안정적이지만, 에지가 넓게 나타나 Localization(위치 정확도)이 낮아질 수 있다.

---

## 7. Noise Effect(잡음 영향) - 왜 미분 전에 평활화하는가?

![](09_edge_assets/11_noise_effect.png)

원본 신호 $`f(x)`$에 작은 잡음이 끊임없이 있으면, 이웃 값의 차이를 구하는 미분 결과에서 잡음이 큰 양수·음수 진동으로 확대된다. 그 결과 실제 에지 주변의 피크가 잡음에 묻힌다.

### 7.1 Smoothing first(먼저 평활화)

![](09_edge_assets/12_smoothing_first.png)

$`h(x)`$를 Gaussian smoothing filter(가우시안 평활화 필터), $`f(x)`$를 원본 신호라고 하자.

1. $`h*f`$: 원본에 평활화를 적용하여 작은 잡음을 줄인다.
2. $`\frac{\partial}{\partial x}(h*f)`$: 부드러워진 신호를 미분하여 에지 반응을 구한다.

단점은 Convolution(컨볼루션)을 평활화와 미분에 각각 적용하면 두 번의 연산이 필요하다는 것이다.

### 7.2 평활화와 미분을 한 번으로 합치는 방법

$`f`$를 원본 영상, $`h`$를 Gaussian filter(가우시안 필터), $`d_x`$를 $`x`$방향 미분 필터라고 하자.

#### 기존 방법: 영상에 두 번 Convolution

먼저 원본 영상에 Gaussian filter를 적용하여 잡음을 줄인다.

```math
g=h*f
```

그다음 평활화된 영상 $`g`$에 미분 필터를 적용하여 에지를 검출한다.

```math
R=d_x*g=d_x*(h*f)
```

따라서 기존 방법은 다음과 같이 영상에 Convolution(컨볼루션)을 두 번 수행한다.

```math
\boxed{
f
\xrightarrow{\,h\,}
\text{평활화 영상}
\xrightarrow{\,d_x\,}
\text{에지 영상}
}
```

#### 개선 방법: 두 필터를 미리 하나로 합치기

Convolution에는 다음과 같이 괄호의 위치를 바꿀 수 있는 Associative property(결합 법칙)가 있다.

```math
d_x*(h*f)=(d_x*h)*f
```

따라서 Gaussian filter $`h`$와 미분 필터 $`d_x`$를 먼저 합쳐 새로운 필터 $`k_x`$를 만든다.

```math
k_x=d_x*h
```

이 필터는 Gaussian filter를 미분한 것과 같으므로 다음과 같이 나타낼 수 있다.

```math
k_x=\frac{\partial h}{\partial x}
```

따라서 최종 결과는 다음과 같다.

```math
R=k_x*f
=
\left(\frac{\partial h}{\partial x}\right)*f
```

즉, 원본 영상에는 합쳐진 필터 $`k_x`$만 한 번 적용하면 된다.

```math
\boxed{
f
\xrightarrow{\,k_x=\frac{\partial h}{\partial x}\,}
\text{에지 영상}
}
```

이를 수식으로 정리하면 다음과 같다.

```math
\boxed{
\frac{\partial}{\partial x}(h*f)
=
\left(\frac{\partial h}{\partial x}\right)*f
}
```

> [!IMPORTANT]
> **핵심**\
> 평활화와 미분 중 하나를 생략한 것이 아니다.\
> Gaussian filter와 미분 필터를 **미리 하나의 필터로 합친 것**이다.
>
> ```math
> \text{Gaussian 평활화 후 미분}
> =
> \text{Gaussian 미분 필터를 한 번 적용}
> ```
>
> 따라서 영상에 수행하는 Convolution 횟수를 **두 번에서 한 번으로 줄일 수 있다.**

---

## 8. FDG - First Derivative of Gaussian(가우시안 1차 미분)

![](09_edge_assets/13_fdg.png)

FDG(First Derivative of Gaussian)는 Gaussian filter를 미리 미분하여 만든 필터이다.

```math
\text{FDG kernel}
=
\frac{\partial h}{\partial x}
```

기존 방법은 원본 영상 $`f`$에 Gaussian smoothing(가우시안 평활화)을 적용한 다음, 그 결과를 다시 미분한다.

```math
f
\xrightarrow{\,h\,}
h*f
\xrightarrow{\,\frac{\partial}{\partial x}\,}
\frac{\partial}{\partial x}(h*f)
```

하지만 Convolution의 미분 성질에 의해 다음 두 식의 결과는 같다.

```math
\frac{\partial}{\partial x}(h*f)
=
\left(\frac{\partial h}{\partial x}\right)*f
```

따라서 평활화와 미분 기능이 합쳐진 FDG kernel을 원본 영상에 한 번만 Convolution하면 동일한 에지 결과를 얻을 수 있다.

```math
f
\xrightarrow{\,\frac{\partial h}{\partial x}\,}
\text{에지 결과}
```

> [!IMPORTANT]
> **핵심**\
> FDG는 평활화나 미분을 생략한 것이 아니다.\
> Gaussian filter와 미분 필터를 미리 하나로 합쳐서, 원본 영상에 적용하는 Convolution 횟수를 두 번에서 한 번으로 줄인 것이다.

### 8.1 2D Gaussian과 FDG 공식

```math
h_\sigma(u,v)
=
\frac{1}{2\pi\sigma^2}
\exp\left(
-\frac{u^2+v^2}{2\sigma^2}
\right)
```

$`v`$ 방향 미분은

```math
\frac{\partial h_\sigma(u,v)}{\partial v}
=
-\frac{v}{2\pi\sigma^4}
\exp\left(
-\frac{u^2+v^2}{2\sigma^2}
\right)
```

이다. $`u`$ 방향은 식의 $`v`$를 $`u`$로 바꾸면 된다.

### 8.2 FDG 형상을 직관적으로 이해하기

- Gaussian은 중심을 기준으로 좌우 대칭인 Even function(짝함수)이다.
- Gaussian의 1차 미분은 한쪽은 양수, 반대쪽은 음수인 Odd function(홀함수)이다.
- 중심에서는 $`u=0`$ 또는 $`v=0`$이므로 FDG 값이 0이다.
- 이산 FDG kernel의 전체 계수 합은 이상적으로 0이다. 그래서 밝기가 일정한 영역에서 출력이 0이 된다.

---

## 9. LoG - Laplacian of Gaussian(가우시안 라플라시안)

![](09_edge_assets/14_log.png)

LoG는 Gaussian smoothing과 2차 미분인 Laplacian을 결합한다.

```math
\nabla^2(h*f)
=
(\nabla^2h)*f
```

따라서 Gaussian으로 평활화한 후 Laplacian을 적용하는 두 단계도 **LoG kernel과 원본 영상의 한 번 Convolution**으로 구현할 수 있다.

2D Gaussian의 LoG는 다음과 같이 쓸 수 있다.

```math
\nabla^2 h_\sigma(u,v)
=
\frac{u^2+v^2-2\sigma^2}{2\pi\sigma^6}
\exp\left(
-\frac{u^2+v^2}{2\sigma^2}
\right)
```

> [!NOTE]
> **에지를 찾는 방법**\
> LoG kernel을 영상에 적용한 결과에서 양수에서 음수로, 또는 음수에서 양수로 바뀌는 Zero-crossing(0 교차)을 찾는다. 잡음으로 생긴 매우 작은 부호 변화를 제외하기 위해 반응 크기 기준을 함께 둘 수 있다.

### 9.1 FDG와 LoG 비교

| 항목 | FDG | LoG |
|---|---|---|
| 미분 차수 | 1차 | 2차 |
| 주요 에지 표시 | Gradient magnitude의 피크 | 응답의 Zero-crossing |
| 방향 | $`u`$, $`v`$ 미분 성분으로 구할 수 있음 | Laplacian 값 하나만으로는 방향을 바로 알 수 없음 |
| 잡음 | Gaussian이 포함되어 단순 미분보다 안정적 | 2차 미분이므로 부호 변화 해석에 주의 |

### 9.2 2D 형상

![](09_edge_assets/15_2d_operators.png)

- Gaussian: 중심이 가장 높은 종 모양이며 모든 값이 양수다.
- FDG: 중심을 기준으로 한쪽은 양수, 반대쪽은 음수인 산과 골의 형태다.
- LoG: 중심 부호와 주변 고리의 부호가 반대인 Mexican-hat(멕시칸 모자) 형태다. 마스크의 부호를 전체로 반전해도 Zero-crossing 위치는 같다.

---

## 10. $`\sigma`$(시그마)와 Kernel size(커널 크기)

$`\sigma`$는 Gaussian의 넓이를 결정한다.

- $`\sigma`$가 작음: 좁은 범위를 평활화하여 세부 에지를 더 많이 남김. 잡음 억제는 약함.
- $`\sigma`$가 큼: 넓은 범위를 평활화하여 잡음에 더 강함. 작은 에지가 사라지고 위치가 더 퍼질 수 있음.

강의자료의 C++ 코드는 커널의 Half size(한쪽 반지름) $`n_{half}`$를 다음과 비슷하게 정한다.

```cpp
int nHalf = (3.0 * sigma < 2.5)
              ? 2
              : (int)(3.0 * sigma + 0.5);
int maskLength = 2 * nHalf + 1;
```

즉 Gaussian의 중심에서 대략 $`\pm3\sigma`$까지 포함하며, 너무 작은 커널을 피하기 위해 최소 $`5\times5`$를 사용한다.

| $`\sigma`$ | $`n_{half}`$ | Kernel size |
|---:|---:|---:|
| 0.5 | 2 | $`5\times5`$ |
| 1.0 | 3 | $`7\times7`$ |
| 1.2 | 4 | $`9\times9`$ |
| 1.5 | 5 | $`11\times11`$ |

> [!TIP]
> **계산 순서**\
> $`3\sigma`$ 계산 → $`3\sigma<2.5`$인지 판단 → 아니면 $`3\sigma+0.5`$를 정수형으로 변환 → $`2n_{half}+1`$ 계산의 순서로 풀면 된다.

---

## 11. FDG C++ 구현 해석

![](09_edge_assets/16_fdg_cpp.png)

### 11.1 Kernel generation(커널 생성)

코드의 핵심은 다음과 같다.

```cpp
dTmp = -i * exp(-(i * i) / dSigma2);
mKernelY[ii][jj] = dTmp * exp(-(j * j) / dSigma2);
mKernelX[jj][ii] = mKernelY[ii][jj];
```

- `-i`: Gaussian을 미분했을 때 생기는 위치 항이다.
- 두 `exp(...)`: $`i`$ 방향과 $`j`$ 방향의 Gaussian 감쇠를 나타낸다.
- `mKernelX[jj][ii]`: $`Y`$ 방향 커널을 Transpose(전치)하여 $`X`$ 방향 커널을 만든다.
- `dScale`: 한쪽 Lobe(로브)의 합을 이용해 Kernel scale(커널 크기)를 정규화한다.

FDG 커널은 중심을 기준으로 부호가 반대이므로, 평탄한 영역에서 양수와 음수가 상쇄된다.

### 11.2 Gradient convolution(기울기 컨볼루션)

![](09_edge_assets/17_kfc_gradient.png)

영상의 각 픽셀에서 두 커널을 적용한다.

```cpp
dGradX += image[i+r][j+c] * kernelX[rr][cc];
dGradY += image[i+r][j+c] * kernelY[rr][cc];
```

강의 코드는 크기를

```cpp
dMag = abs(dGradX) + abs(dGradY);
```

로 구한다. 이것은 정확한 Euclidean magnitude(유클리드 크기)

```math
\sqrt{G_x^2+G_y^2}
```

을 다음 값으로 근사한 것이다.

```math
|G_x|+|G_y|
```

곱셈과 제곱근이 필요하지 않아 계산이 간단하지만, 숫자값은 정확한 크기와 다를 수 있다.

예를 들어 $`G_x=-6`$, $`G_y=8`$이라면

```math
\sqrt{(-6)^2+8^2}=10,
\qquad
|-6|+|8|=14
```

이다.

> [!WARNING]
> **좌표와 부호**\
> 영상 배열은 보통 Row(행)이 아래쪽으로 증가한다. 수학의 $`y`$ 축은 위쪽으로 증가하는 경우가 많으므로, Kernel(커널) 배치와 좌표 규약에 따라 $`G_y`$와 $`\theta`$의 부호가 반전될 수 있다. 시험에서는 강의자료의 마스크 배치를 그대로 사용한다.

---
