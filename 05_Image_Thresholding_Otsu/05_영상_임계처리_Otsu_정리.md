# 05. Image Thresholding(영상 임계처리) - Otsu Algorithm(오쓰 알고리즘)

## 0. 전체 흐름 먼저 보기

> [!NOTE]
> **이번 강의의 핵심**
> 1. Otsu's Algorithm(오쓰 알고리즘)은 Histogram(히스토그램)을 두 Class(클래스)로 가장 잘 나누는 Global Threshold(전역 임계값)를 자동으로 선택한다.
> 2. Within-class Variance(클래스 내 분산)를 최소화하는 것은 Between-class Variance(클래스 간 분산)를 최대화하는 것과 같다.
> 3. 그 이유는 Total Variance(전체 분산)가 Threshold(임계값)와 무관한 Constant(상수)이기 때문이다.
> 4. 조명이 위치에 따라 달라지면 Adaptive Thresholding(적응형 임계처리)을 사용하며, Integral Image(적분 영상)로 지역 합을 빠르게 계산한다.

**Otsu를 이해하기 위한 확률·통계 기초**

Otsu Algorithm(오쓰 알고리즘)에 필요한 통계는 많지 않다. 다음 네 가지만 이해하면 된다.

1. **Probability(확률)**: 전체 중에서 어떤 값이 차지하는 비율
2. **Mean(평균)**: 값들의 중심
3. **Variance(분산)**: 값들이 평균에서 퍼진 정도
4. **Weighted Mean(가중평균)**: 많이 등장한 값에 더 큰 비중을 주는 평균

### 0.1 기호를 먼저 해석하기

| 기호         | 읽는 법     | 이 자료에서의 뜻            |
| ---------- | -------- | -------------------- |
| $`i`$        | 아이       | 픽셀의 밝기값, $`0\sim255`$  |
| $`n(i)`$     | 엔 아이     | 밝기값 $`i`$인 픽셀의 개수      |
| $`N`$        | 엔        | 영상의 전체 픽셀 수          |
| $`P(i)`$     | 피 아이     | 밝기값 $`i`$가 나타날 비율      |
| $`\sum`$     | 시그마      | 정해진 범위의 값을 모두 더하라는 뜻 |
| $`\mu`$      | 뮤        | Mean(평균)             |
| $`\sigma^2`$ | 시그마 제곱   | Variance(분산)         |
| $`q_1,q_2`$  | 큐 원, 큐 투 | 각 클래스가 차지하는 비율       |
| $`t`$        | 티        | Threshold(임계값)       |
| $`\arg\min`$ | 아그 민     | 식의 값을 가장 작게 만드는 입력값  |
| $`\arg\max`$ | 아그 맥스    | 식의 값을 가장 크게 만드는 입력값  |

> [!TIP]
> **시그마 $`\sum`$ 읽는 방법**\
> $`\sum_{i=0}^{255}n(i)`$는 “$`i`$가 0부터 255까지 변할 때 $`n(i)`$를 전부 더한다”는 뜻이다. 새로운 연산이 아니라 긴 덧셈을 짧게 쓴 기호다.

### 0.2 하나의 작은 영상을 계속 예제로 사용하기

픽셀 네 개의 밝기가 다음과 같다고 하자.

```math
[0,\;0,\;2,\;2]
```

전체 픽셀 수는 $`N=4`$이다.

| 밝기 $`i`$ | 개수 $`n(i)`$ | 비율 $`P(i)=n(i)/N`$ |
| ---: | ---: | ---: |
| 0 | 2개 | $`2/4=0.5`$ |
| 2 | 2개 | $`2/4=0.5`$ |

밝기 0이 나올 확률이 0.5라는 말은 어려운 확률 실험을 뜻하는 것이 아니다. **전체 픽셀의 절반이 밝기 0**이라는 뜻이다.

```math
P(0)+P(2)=0.5+0.5=1
```

모든 비율을 더하면 전체인 1, 즉 100%가 된다.

### 0.3 Mean(평균)은 밝기의 중심

보통 평균은 값을 모두 더한 뒤 개수로 나눈다.

```math
\text{평균}=\frac{0+0+2+2}{4}=1
```

같은 계산을 밝기별 비율로 쓰면 다음과 같다.

```math
\text{평균}=0\times0.5+2\times0.5=1
```

두 계산은 완전히 같다. Otsu 식은 픽셀을 한 개씩 더하지 않고 Histogram(히스토그램)의 비율을 사용하기 때문에 두 번째 표현을 사용한다.

> [!IMPORTANT]
> **평균의 직관**\
> 평균은 밝기들이 균형을 이루는 중심점이라고 생각하면 된다. 예제에서는 0과 2의 가운데인 1이 평균이다.

### 0.4 Variance(분산)는 밝기가 퍼진 정도

분산은 각 값이 평균에서 얼마나 떨어져 있는지를 평균 낸 값이다.

예제의 평균은 1이므로 다음 순서로 계산한다.

| 밝기 $`i`$ | 평균과의 차이 $`i-1`$ | 차이의 제곱 $`(i-1)^2`$ | 비율을 곱한 값 |
| ---: | ---: | ---: | ---: |
| 0 | $`-1`$ | 1 | $`1\times0.5=0.5`$ |
| 2 | 1 | 1 | $`1\times0.5=0.5`$ |

```math
\text{분산}=0.5+0.5=1
```

차이를 제곱하는 이유는 다음과 같다.

- 음수와 양수가 서로 상쇄되는 것을 막는다.
- 평균에서 멀리 떨어진 값을 더 크게 반영한다.

> [!NOTE]
> **분산의 크기 비교**
> - $`[1,1,1,1]`$: 모두 평균과 같으므로 분산은 0
> - $`[0,0,2,2]`$: 평균 주변에 조금 퍼져 있으므로 분산은 1
> - $`[0,0,10,10]`$: 평균에서 멀리 퍼져 있으므로 분산이 더 큼

### 0.5 Weighted Mean(가중평균)은 무엇인가?

두 반의 평균을 합칠 때 학생 수가 다르면 단순히 두 평균을 더해서 2로 나누면 안 된다. 학생이 많은 반의 평균을 더 크게 반영해야 한다.

Otsu에서도 두 클래스의 크기가 다를 수 있으므로 다음처럼 계산한다.

```math
\text{전체 평균}
=(\text{1번 클래스 비율})(\text{1번 클래스 평균})
+(\text{2번 클래스 비율})(\text{2번 클래스 평균})
```

이것이 뒤에서 나오는 식이다.

```math
\mu_g=q_1\mu_1+q_2\mu_2
```

> [!NOTE]
> **통계 기초 한 줄 정리**\
> 확률 $`P(i)`$는 **픽셀의 비율**, 평균 $`\mu`$는 **밝기의 중심**, 분산 $`\sigma^2`$는 **밝기가 중심에서 퍼진 정도**다.

---

## 1. Image Thresholding(영상 임계처리) 복습

Gray Image(회색조 영상) $`g(i,j)`$를 Threshold(임계값) $`t`$와 비교하여 Binary Image(이진 영상) $`b(i,j)`$로 변환한다.

```math
b(i,j)=
\begin{cases}
0 & g(i,j)\le t\\
1\text{ 또는 }255 & g(i,j)>t
\end{cases}
```

하나의 임계값 $`t`$는 Histogram을 다음 두 클래스로 나눈다.

```math
C_1=\{0,1,\ldots,t\},
\qquad
C_2=\{t+1,t+2,\ldots,255\}
```

- $`C_1`$: Background Class(배경 클래스) 또는 어두운 영역
- $`C_2`$: Foreground Class(전경 클래스) 또는 밝은 영역

> [!NOTE]
> 두 클래스 중 어느 쪽이 물체인지는 영상에 따라 달라진다. Otsu Algorithm은 물체의 의미를 판단하는 것이 아니라 밝기 분포를 두 집단으로 나눈다.

---

## 2. Histogram을 Probability Distribution(확률 분포)로 표현

![강의 원본: 전체 픽셀 수, 전체 평균과 전체 분산](assets/05_image_thresholding/01_total_variance.png)

8-bit Gray Image의 밝기값은 $`0\sim255`$이다.

### 2.1 전체 픽셀 수

밝기값 $`i`$를 가진 픽셀의 개수를 $`n(i)`$라고 하면 전체 픽셀 수 $`N`$은 다음과 같다.

```math
\boxed{
N=\sum_{i=0}^{255}n(i)
}
```

이 식은 밝기 0인 픽셀 개수부터 밝기 255인 픽셀 개수까지 모두 더한다는 뜻이다.

```math
N=n(0)+n(1)+n(2)+\cdots+n(255)
```

예를 들어 $`[0,0,2,2]`$에서는 $`n(0)=2`$, $`n(2)=2`$이고 나머지는 0이므로 $`N=4`$이다.

### 2.2 밝기값의 확률

```math
\boxed{
P(i)=\frac{n(i)}{N}
}
```

여기서 Probability(확률)는 단순히 **전체 픽셀 중 밝기 $`i`$인 픽셀의 비율**이다.

예를 들어 전체 4개 중 밝기 0인 픽셀이 2개라면:

```math
P(0)=\frac{n(0)}{N}=\frac{2}{4}=0.5
```

즉, 픽셀의 50%가 밝기 0이다.

모든 밝기값의 확률을 더하면 1이다.

```math
\boxed{
\sum_{i=0}^{255}P(i)=1
}
```

> [!NOTE]
> **왜 합이 1인가?**\
> 모든 밝기값의 픽셀을 합치면 영상 전체가 된다. 따라서 모든 밝기 비율의 합은 $`1=100\%`$이다.

### 2.3 Global Mean(전체 평균)

```math
\boxed{
\mu_g=\sum_{i=0}^{255}iP(i)
}
```

#### 기호의 뜻

- $`\mu_g`$: 영상 전체의 평균 밝기
- $`i`$: 현재 계산 중인 밝기값
- $`P(i)`$: 밝기값 $`i`$가 영상에서 차지하는 비율
- $`iP(i)`$: 밝기값에 등장 비율을 반영한 값

이 식을 말로 읽으면 다음과 같다.

> **각 밝기값에 그 밝기가 등장한 비율을 곱하고, 모두 더한다.**

일반적인 평균과 같은 식인지 확인해 보자.

```math
\begin{aligned}
\mu_g
&=\sum_{i=0}^{255}iP(i)\\
&=\sum_{i=0}^{255}i\frac{n(i)}{N}\\
&=\frac{\sum_{i=0}^{255}i\,n(i)}{N}
\end{aligned}
```

$`i\,n(i)`$는 밝기값 $`i`$를 그 픽셀 개수만큼 더한 값이다. 따라서 마지막 식은 **모든 픽셀 밝기의 합을 전체 픽셀 수로 나눈 일반적인 평균**과 같다.

#### 작은 숫자로 계산하기

픽셀값이 $`[0,0,2,2]`$라면:

```math
\begin{aligned}
\mu_g
&=0\times P(0)+2\times P(2)\\
&=0\times0.5+2\times0.5\\
&=1
\end{aligned}
```

> [!NOTE]
> **2.3의 핵심**\
> Global Mean(전체 평균)은 영상의 대표 밝기이자 Histogram의 중심이다. 예제 영상의 밝기 중심은 1이다.

### 2.4 Total Variance(전체 분산)

```math
\boxed{
\sigma_g^2
=\sum_{i=0}^{255}(i-\mu_g)^2P(i)
}
```

#### 기호의 뜻

- $`\sigma_g^2`$: 영상 전체 밝기의 분산
- $`i-\mu_g`$: 밝기값 $`i`$가 전체 평균에서 떨어진 거리
- $`(i-\mu_g)^2`$: 거리의 제곱
- $`P(i)`$: 그 밝기값이 등장하는 비율

이 식은 다음 네 단계로 계산한다.

1. 전체 평균 $`\mu_g`$를 구한다.
2. 각 밝기에서 평균을 뺀다.
3. 그 차이를 제곱한다.
4. 밝기별 비율을 곱한 뒤 모두 더한다.

#### 작은 숫자로 계산하기

$`[0,0,2,2]`$의 전체 평균은 $`\mu_g=1`$이었다.

```math
\begin{aligned}
\sigma_g^2
&=(0-1)^2P(0)+(2-1)^2P(2)\\
&=(-1)^2(0.5)+(1)^2(0.5)\\
&=0.5+0.5\\
&=1
\end{aligned}
```

| 분산의 크기 | 의미 |
| --- | --- |
| 작음 | 픽셀 밝기들이 평균 근처에 모여 있음 |
| 큼 | 어두운 픽셀과 밝은 픽셀이 넓게 퍼져 있음 |
| 0 | 모든 픽셀의 밝기가 같음 |

> [!WARNING]
> **평균과 분산을 구분하기**\
> 평균은 **어디를 중심으로 모였는가**를 나타내고, 분산은 **그 중심에서 얼마나 퍼졌는가**를 나타낸다.

> [!IMPORTANT]
> **왜 전체 분산은 Constant인가?**\
> $`P(i)`$와 $`\mu_g`$는 원본 영상의 전체 Histogram만으로 결정된다. 임계값 $`t`$는 원본 픽셀을 바꾸는 것이 아니라 두 그룹으로 나누는 위치만 바꾼다. 따라서 $`t`$가 바뀌어도 $`P(i)`$, $`\mu_g`$, $`\sigma_g^2`$는 변하지 않는다.

> [!NOTE]
> **2.4의 핵심**\
> Total Variance(전체 분산)는 영상 전체 밝기의 퍼짐 정도다. Otsu가 임계값을 움직여도 원본 영상 자체는 그대로이므로 전체 분산도 그대로다.

---

## 3. Threshold로 나눈 두 Class의 통계량

![강의 원본: 클래스별 확률, 평균과 분산](assets/05_image_thresholding/02_individual_class_variance.png)

이제 하나였던 Histogram을 임계값 $`t`$를 기준으로 두 그룹으로 나눈다.

- $`C_1`$: 밝기 $`0\sim t`$인 픽셀 그룹
- $`C_2`$: 밝기 $`t+1\sim255`$인 픽셀 그룹

이 단원에서는 각 그룹에 대해 다음 세 가지를 구한다.

1. 그룹에 픽셀이 얼마나 들어 있는가? → Class Probability(클래스 확률)
2. 그룹의 대표 밝기는 얼마인가? → Class Mean(클래스 평균)
3. 그룹 내부의 밝기가 얼마나 흩어져 있는가? → Class Variance(클래스 분산)

> [!NOTE]
> **계속 사용할 예제**\
> 픽셀값을 $`[0,1,4,5]`$, 임계값을 $`t=1`$이라고 하자.\
> 그러면 $`C_1=[0,1]`$, $`C_2=[4,5]`$로 나뉜다.

### 3.1 Class Probability(클래스 확률)

```math
\boxed{
q_1(t)=\sum_{i=0}^{t}P(i)
}
```

```math
\boxed{
q_2(t)=\sum_{i=t+1}^{255}P(i)=1-q_1(t)
}
```

따라서:

```math
\boxed{q_1(t)+q_2(t)=1}
```

$`q_1`$과 $`q_2`$는 어려운 확률이 아니라 **각 그룹에 들어간 픽셀의 비율**이다.

예제에서는 전체 4개 중 각 클래스에 2개씩 들어 있으므로:

```math
q_1=\frac{2}{4}=0.5,
\qquad
q_2=\frac{2}{4}=0.5
```

두 그룹을 합치면 전체 픽셀이 되므로 항상 $`q_1+q_2=1`$이다.

### 3.2 Class Mean(클래스 평균)

```math
\boxed{
\mu_1(t)
=\frac{\displaystyle\sum_{i=0}^{t}iP(i)}{q_1(t)}
}
```

```math
\boxed{
\mu_2(t)
=\frac{\displaystyle\sum_{i=t+1}^{255}iP(i)}{q_2(t)}
}
```

전체 평균은 두 클래스 평균의 Weighted Average(가중평균)이다.

```math
\boxed{
\mu_g=q_1(t)\mu_1(t)+q_2(t)\mu_2(t)
}
```

Class Mean은 각 그룹에 포함된 픽셀들끼리 구한 평균이다.

예제에서:

```math
\mu_1=\frac{0+1}{2}=0.5,
\qquad
\mu_2=\frac{4+5}{2}=4.5
```

전체 평균은 두 클래스 평균을 클래스 크기에 맞게 합친 Weighted Mean(가중평균)이다.

```math
\mu_g
=(0.5)(0.5)+(0.5)(4.5)
=2.5
```

직접 계산한 평균 $`(0+1+4+5)/4=2.5`$와 같다.

> [!TIP]
> **왜 $`q`$를 곱하는가?**\
> 픽셀 수가 많은 클래스의 평균을 전체 평균에 더 크게 반영하기 위해서다. 두 클래스의 크기가 같을 때만 두 평균을 단순히 2로 나눈 결과와 같다.

### 3.3 Individual-class Variance(개별 클래스 분산)

```math
\boxed{
\sigma_1^2(t)
=\sum_{i=0}^{t}
(i-\mu_1(t))^2\frac{P(i)}{q_1(t)}
}
```

```math
\boxed{
\sigma_2^2(t)
=\sum_{i=t+1}^{255}
(i-\mu_2(t))^2\frac{P(i)}{q_2(t)}
}
```

$`\sigma_1^2`$와 $`\sigma_2^2`$는 각 클래스 내부에서 밝기들이 해당 클래스 평균 주변에 얼마나 모여 있는지를 나타낸다.

예제의 첫 번째 클래스 $`C_1=[0,1]`$에서 평균은 0.5이다.

```math
\sigma_1^2
=\frac{(0-0.5)^2+(1-0.5)^2}{2}
=0.25
```

두 번째 클래스 $`C_2=[4,5]`$도 같은 방식으로 계산하면:

```math
\sigma_2^2
=\frac{(4-4.5)^2+(5-4.5)^2}{2}
=0.25
```

두 클래스 모두 내부 값들이 서로 가까우므로 분산이 작다.

> [!NOTE]
> **왜 $`P(i)`$를 $`q_k`$로 나누는가?**\
> $`P(i)`$는 전체 영상에서의 비율이다. 클래스 내부의 평균과 분산을 구하려면 그 클래스를 다시 100%로 맞춰야 하므로 클래스 비율 $`q_k`$로 나눈다.

> [!WARNING]
> **분모가 0인 경우**\
> $`q_1(t)=0`$ 또는 $`q_2(t)=0`$이면 클래스 평균과 분산을 계산할 수 없다. 실제 구현에서는 빈 클래스가 만들어지는 임계값을 건너뛴다.

---

## 4. Within-class Variance(클래스 내 분산)

![강의 원본: 클래스 내 분산 최소화](assets/05_image_thresholding/03_within_class_variance.png)

각 클래스 분산에 해당 클래스가 차지하는 확률을 곱하여 더한다.

```math
\boxed{
\sigma_w^2(t)
=q_1(t)\sigma_1^2(t)+q_2(t)\sigma_2^2(t)
}
```

말로 쓰면 다음과 같다.

```math
\text{클래스 내 분산}
=(\text{1번 클래스 비율})(\text{1번 클래스 분산})
+(\text{2번 클래스 비율})(\text{2번 클래스 분산})
```

예제에서는:

```math
\sigma_w^2
=(0.5)(0.25)+(0.5)(0.25)
=0.25
```

좋은 Threshold는 각 클래스 내부의 밝기값을 서로 비슷하게 만든다. 따라서 Otsu의 원래 목적은 Within-class Variance를 최소화하는 것이다.

```math
\boxed{
t^*=\underset{t}{\arg\min}\;\sigma_w^2(t)
}
```

> [!TIP]
> **직관**\
> 골짜기에 임계값을 놓으면 왼쪽 봉우리와 오른쪽 봉우리가 각각 하나의 클래스가 된다. 각 클래스 내부는 좁게 모이고, $`\sigma_w^2(t)`$가 작아진다.

> [!NOTE]
> **잘못 나눈 경우**\
> 어두운 픽셀과 밝은 픽셀이 같은 클래스에 섞이면 클래스 내부 값들의 차이가 커진다. 그러면 Within-class Variance(클래스 내 분산)가 커진다. 따라서 Otsu는 이 값이 가장 작은 분할을 찾는다.

---

## 5. Between-class Variance(클래스 간 분산)

![강의 원본: 두 클래스 평균과 전체 평균](assets/05_image_thresholding/04_between_class_concept.png)

두 클래스 평균이 전체 평균에서 얼마나 멀리 떨어졌는지 측정한다.

```math
\boxed{
\sigma_b^2(t)
=q_1(t)(\mu_1-\mu_g)^2
+q_2(t)(\mu_2-\mu_g)^2
}
```

말로 쓰면 다음과 같다.

```math
\text{클래스 간 분산}
=\text{두 클래스의 대표 밝기가 서로 얼마나 떨어져 있는가}
```

예제에서는 $`q_1=q_2=0.5`$, $`\mu_1=0.5`$, $`\mu_2=4.5`$, $`\mu_g=2.5`$이므로:

```math
\begin{aligned}
\sigma_b^2
&=(0.5)(0.5-2.5)^2+(0.5)(4.5-2.5)^2\\
&=(0.5)(4)+(0.5)(4)\\
&=4
\end{aligned}
```

두 클래스의 평균이 0.5와 4.5로 멀리 떨어져 있으므로 클래스 간 분산은 크게 나온다.

두 클래스가 잘 분리되면 $`\mu_1`$과 $`\mu_2`$의 차이가 커지므로 Between-class Variance가 커진다.

### 5.1 간단한 형태로 변형

이 절은 Between-class Variance의 긴 식을 실제 계산에 편한 식으로 바꾸는 과정이다. 처음 읽을 때는 전개를 모두 외우기보다 **$`q_1+q_2=1`$과 전체 평균이 가중평균이라는 사실을 사용한다**는 흐름을 먼저 이해하면 된다.

전체 평균 관계식에서:

```math
\mu_g=q_1\mu_1+q_2\mu_2,
\qquad q_1+q_2=1
```

첫 번째 평균 차이는:

```math
\begin{aligned}
\mu_1-\mu_g
&=\mu_1-(q_1\mu_1+q_2\mu_2)\\
&=(1-q_1)\mu_1-q_2\mu_2\\
&=q_2(\mu_1-\mu_2)
\end{aligned}
```

두 번째 평균 차이는:

```math
\begin{aligned}
\mu_2-\mu_g
&=\mu_2-(q_1\mu_1+q_2\mu_2)\\
&=-q_1(\mu_1-\mu_2)
\end{aligned}
```

이를 $`\sigma_b^2(t)`$에 대입한다.

```math
\begin{aligned}
\sigma_b^2(t)
&=q_1q_2^2(\mu_1-\mu_2)^2
+q_2q_1^2(\mu_1-\mu_2)^2\\
&=q_1q_2(q_1+q_2)(\mu_1-\mu_2)^2
\end{aligned}
```

$`q_1+q_2=1`$이므로:

```math
\boxed{
\sigma_b^2(t)
=q_1(t)q_2(t)(\mu_1(t)-\mu_2(t))^2
}
```

> [!TIP]
> **수식이 어렵다면 이렇게 읽기**\
> `클래스 간 분산 = 1번 클래스 비율 × 2번 클래스 비율 × 두 클래스 평균 차이의 제곱`
>
> 시험 계산에서는 이 마지막 형태를 사용하는 것이 가장 간단하다.

> [!IMPORTANT]
> **식의 의미**\
> 두 클래스의 크기가 지나치게 불균형하지 않고 $`q_1q_2`$가 충분히 크며, 두 평균의 차이 $`|\mu_1-\mu_2|`$가 클수록 좋은 Threshold이다.

> [!NOTE]
> **Within과 Between의 차이**
> - **Within-class Variance(클래스 내 분산)**: 같은 그룹 안의 값들이 얼마나 흩어졌는가 → 작을수록 좋음
> - **Between-class Variance(클래스 간 분산)**: 두 그룹의 대표값이 얼마나 떨어졌는가 → 클수록 좋음

---

## 6. 중간고사 핵심: \`const.\`가 나오는 이유 증명

![강의 원본: 전체·클래스 내·클래스 간 분산의 관계](assets/05_image_thresholding/05_variance_relation.png)

증명할 식은 다음과 같다.

```math
\boxed{
\sigma_g^2
=\sigma_w^2(t)+\sigma_b^2(t)
=\operatorname{const.}
}
```

### 6.1 강의자료의 전체 분산을 두 Class로 분리

강의자료에서 전체 분산은 다음과 같다.

```math
\sigma_g^2
=\sum_{i=0}^{255}(i-\mu_g)^2P(i)
```

Threshold(임계값) $`t`$를 기준으로 $`0\sim t`$와 $`t+1\sim255`$로 나누면:

```math
\begin{aligned}
\sigma_g^2
&=\sum_{i=0}^{t}(i-\mu_g)^2P(i)\\
&\quad+\sum_{i=t+1}^{255}(i-\mu_g)^2P(i)
\end{aligned}
```

### 6.2 첫 번째 Class 전개

강의자료의 첫 번째 Class Mean(클래스 평균) $`\mu_1`$을 이용하여 다음처럼 쓴다.

```math
i-\mu_g=(i-\mu_1)+(\mu_1-\mu_g)
```

이를 첫 번째 클래스 식에 대입하여 전개하면:

```math
\begin{aligned}
&\sum_{i=0}^{t}(i-\mu_g)^2P(i)\\
&=\sum_{i=0}^{t}(i-\mu_1)^2P(i)\\
&\quad+2(\mu_1-\mu_g)
\sum_{i=0}^{t}(i-\mu_1)P(i)\\
&\quad+(\mu_1-\mu_g)^2
\sum_{i=0}^{t}P(i)
\end{aligned}
```

### 6.3 Cross Term(교차항)이 0이 되는 과정

강의자료에서

```math
q_1(t)=\sum_{i=0}^{t}P(i)
```

이고,

```math
\mu_1(t)
=\frac{\displaystyle\sum_{i=0}^{t}iP(i)}{q_1(t)}
```

이므로:

```math
\sum_{i=0}^{t}iP(i)=q_1\mu_1
```

따라서 교차항 안쪽은:

```math
\begin{aligned}
\sum_{i=0}^{t}(i-\mu_1)P(i)
&=\sum_{i=0}^{t}iP(i)
-\mu_1\sum_{i=0}^{t}P(i)\\
&=q_1\mu_1-\mu_1q_1\\
&=0
\end{aligned}
```

그러므로 가운데 Cross Term은 사라진다.

강의자료의 Individual-class Variance(개별 클래스 분산) 정의에서:

```math
\sum_{i=0}^{t}(i-\mu_1)^2P(i)=q_1\sigma_1^2
```

이므로 첫 번째 클래스는 다음과 같이 정리된다.

```math
\boxed{
\sum_{i=0}^{t}(i-\mu_g)^2P(i)
=q_1\sigma_1^2+q_1(\mu_1-\mu_g)^2
}
```

### 6.4 두 번째 Class 전개

두 번째 클래스도 강의자료의 $`q_2`$, $`\mu_2`$, $`\sigma_2^2`$ 정의를 이용하여 같은 방법으로 전개한다.

```math
\boxed{
\sum_{i=t+1}^{255}(i-\mu_g)^2P(i)
=q_2\sigma_2^2+q_2(\mu_2-\mu_g)^2
}
```

### 6.5 두 Class의 결과를 더하기

```math
\begin{aligned}
\sigma_g^2
&=q_1\sigma_1^2+q_2\sigma_2^2\\
&\quad+q_1(\mu_1-\mu_g)^2
+q_2(\mu_2-\mu_g)^2
\end{aligned}
```

강의자료에서:

```math
\sigma_w^2(t)
=q_1\sigma_1^2+q_2\sigma_2^2
```

```math
\sigma_b^2(t)
=q_1(\mu_1-\mu_g)^2
+q_2(\mu_2-\mu_g)^2
```

이므로:

```math
\boxed{
\sigma_g^2
=\sigma_w^2(t)+\sigma_b^2(t)
}
```

### 6.6 왜 \`const.\`인가?

강의자료의 Total Variance는:

```math
\sigma_g^2
=\sum_{i=0}^{255}(i-\mu_g)^2P(i)
```

이다. $`P(i)`$와 $`\mu_g`$는 원본 영상의 Histogram(히스토그램)으로 결정되며, 이 식에는 Threshold $`t`$가 포함되지 않는다.

따라서:

```math
\boxed{
\sigma_g^2
=\sigma_w^2(t)+\sigma_b^2(t)
=\operatorname{const.}
}
```

이다.

그리고:

```math
\sigma_w^2(t)
=\sigma_g^2-\sigma_b^2(t)
```

에서 $`\sigma_g^2`$가 상수이므로:

```math
\boxed{
\underset{t}{\arg\min}\;\sigma_w^2(t)
=
\underset{t}{\arg\max}\;\sigma_b^2(t)
}
```

가 성립한다. 즉, 강의자료의 설명처럼 Within-class Variance를 최소화하는 것과 Between-class Variance를 최대화하는 것은 같다.

---

## 7. 숫자로 확인하는 분산 분해

밝기값 $`\{0,1,4,5\}`$가 각각 같은 확률 $`1/4`$로 나타나고, $`t=1`$로 두 클래스를 나눈다고 하자.

```math
C_1=\{0,1\},\qquad C_2=\{4,5\}
```

### 7.1 클래스 확률과 평균

```math
q_1=q_2=\frac12,
\qquad
\mu_1=\frac{0+1}{2}=0.5,
\qquad
\mu_2=\frac{4+5}{2}=4.5
```

```math
\mu_g=\frac{0+1+4+5}{4}=2.5
```

### 7.2 클래스 내 분산

두 클래스의 내부 분산은 모두 $`0.25`$이다.

```math
\sigma_w^2
=\frac12(0.25)+\frac12(0.25)
=0.25
```

### 7.3 클래스 간 분산

```math
\begin{aligned}
\sigma_b^2
&=q_1q_2(\mu_1-\mu_2)^2\\
&=\frac12\cdot\frac12(0.5-4.5)^2\\
&=4
\end{aligned}
```

### 7.4 전체 분산 확인

```math
\sigma_g^2
=\frac{(0-2.5)^2+(1-2.5)^2+(4-2.5)^2+(5-2.5)^2}{4}
=4.25
```

결과적으로:

```math
\boxed{
\sigma_g^2
=\sigma_w^2+\sigma_b^2
=0.25+4
=4.25
}
```

---

## 8. Otsu's Thresholding 계산 절차

![강의 원본: Otsu 알고리즘의 초기화와 재귀 계산](assets/05_image_thresholding/06_otsu_recursion.png)

### 8.0 수식보다 먼저 보는 전체 흐름

컴퓨터는 가능한 임계값을 하나씩 시험한다.

1. $`t=0`$으로 나눠 본다.
2. 두 클래스의 비율 $`q_1,q_2`$를 구한다.
3. 두 클래스의 평균 $`\mu_1,\mu_2`$를 구한다.
4. $`\sigma_b^2=q_1q_2(\mu_1-\mu_2)^2`$를 계산한다.
5. $`t`$를 1씩 증가시키며 반복한다.
6. $`\sigma_b^2`$가 가장 컸던 $`t`$를 최종 임계값으로 선택한다.

> [!NOTE]
> **Otsu가 실제로 찾는 것**\
> 두 그룹의 평균 밝기가 충분히 멀리 떨어지고, 어느 한 그룹이 지나치게 작지 않도록 만드는 임계값을 찾는다.

### 8.1 Initialization(초기화)

```math
q_1(0)=P(0),
\qquad
\mu_1(0)=0
```

전체 평균 $`\mu_g`$는 미리 한 번 계산한다.

Initialization(초기화)은 반복 계산을 시작하기 위한 첫 값을 준비하는 과정이다.

### 8.2 Recursion(재귀적 갱신)

$`t`$에서 $`t+1`$로 임계값을 한 단계 이동할 때:

Recursion(재귀적 갱신)은 모든 값을 처음부터 다시 계산하지 않고, 바로 이전 임계값에서 구한 결과를 재사용하는 방법이다.

```math
\boxed{
q_1(t+1)=q_1(t)+P(t+1)
}
```

임계값을 $`t`$에서 $`t+1`$로 옮기면 밝기 $`t+1`$인 픽셀들이 $`C_2`$에서 $`C_1`$로 이동한다. 따라서 $`C_1`$의 비율에 $`P(t+1)`$만 더하면 된다.

```math
\boxed{
q_2(t+1)=1-q_1(t+1)
}
```

Class 1의 평균은:

```math
\boxed{
\mu_1(t+1)
=\frac{q_1(t)\mu_1(t)+(t+1)P(t+1)}{q_1(t+1)}
}
```

전체 평균 관계를 이용하면 Class 2의 평균은:

```math
\boxed{
\mu_2(t+1)
=\frac{\mu_g-q_1(t+1)\mu_1(t+1)}{1-q_1(t+1)}
}
```

Between-class Variance를 계산한다.

```math
\boxed{
\sigma_b^2(t+1)
=q_1(t+1)q_2(t+1)
(\mu_1(t+1)-\mu_2(t+1))^2
}
```

### 8.3 Optimal Threshold 선택

```math
\boxed{
t^*=\underset{t}{\arg\max}\;\sigma_b^2(t),
\qquad t=1,\ldots,254
}
```

> [!WARNING]
> **`argmax`의 의미**\
> $`\arg\max`$는 가장 큰 분산값 자체가 아니라 그 분산을 만드는 Intensity Value(밝기값) $`t`$를 반환한다.

예를 들어 $`t=80`$일 때 $`\sigma_b^2=100`$, $`t=120`$일 때 $`\sigma_b^2=300`$으로 가장 크다면, 최종 답은 분산값 300이 아니라 <strong>임계값 $`t^*=120`$</strong>이다.

![강의 원본: Otsu Thresholding 적용 예](assets/05_image_thresholding/07_otsu_examples.png)

---

## 9. Global Thresholding의 한계

![강의 원본: 조명 변화에 따른 전역 임계처리의 한계](assets/05_image_thresholding/08_global_threshold_problem.png)

Global Thresholding은 영상 전체에 하나의 Threshold를 사용한다.

하지만 다음 상황에서는 같은 물체도 위치에 따라 밝기가 달라진다.

- Illumination varies spatially(조명이 공간적으로 변함)
- Illumination varies over time(동영상에서 조명이 시간에 따라 변함)
- 그림자, 빛 반사, 조명 기울기 존재

따라서 영상의 위치마다 주변 밝기를 고려하는 Adaptive Thresholding이 필요하다.

| 구분 | Global Thresholding | Adaptive Thresholding |
| --- | --- | --- |
| Threshold 개수 | 영상 전체에 하나 | 픽셀 또는 지역마다 다름 |
| 기준 정보 | 전체 Histogram | 주변 Neighborhood(이웃 영역) |
| 장점 | 계산이 단순하고 빠름 | 불균일한 조명에 강함 |
| 단점 | 조명 변화에 약함 | 계산량과 파라미터가 증가 |

---

## 10. Integral Image(적분 영상)

Integral Image는 좌상단 $`(0,0)`$부터 현재 위치 $`(x,y)`$까지의 픽셀 합을 저장한다.

쉽게 말하면 각 위치에 `왼쪽 위부터 여기까지의 누적 합`을 미리 적어 둔 표이다. Adaptive Thresholding에서는 모든 픽셀 주변의 평균을 반복해서 구해야 하므로, 이 누적 합을 사용하면 계산을 크게 줄일 수 있다.

```math
\boxed{
\operatorname{Int}(x,y)
=\sum_{u=0}^{x}\sum_{v=0}^{y}I(u,v)
}
```

### 10.1 계산 방법

![강의 원본: 행과 열 방향의 누적합 계산](assets/05_image_thresholding/09_integral_image_computation.png)

강의자료의 계산 순서는 다음과 같다.

1. 각 Row(행)에 대해 x축 방향 Cumulative Sum(누적합)을 계산한다.
2. 그 결과에 대해 각 Column(열)의 y축 방향 누적합을 계산한다.

한 번에 표현하면:

```math
\boxed{
\operatorname{Int}(x,y)
=I(x,y)
+\operatorname{Int}(x-1,y)
+\operatorname{Int}(x,y-1)
-\operatorname{Int}(x-1,y-1)
}
```

마지막 항을 빼는 이유는 왼쪽 위 영역이 두 번 더해졌기 때문이다.

### 10.2 Rectangle Sum(사각형 영역 합)

![강의 원본: 적분 영상을 이용한 사각형 합](assets/05_image_thresholding/10_rectangle_sum.png)

좌상단이 $`(L,T)`$이고 우하단이 $`(R,B)`$인 사각형 합은 다음과 같다.

```math
\boxed{
\begin{aligned}
\operatorname{Sum}(L,T,R,B)
&=\operatorname{Int}(R,B)
+\operatorname{Int}(L-1,T-1)\\
&\quad-\operatorname{Int}(L-1,B)
-\operatorname{Int}(R,T-1)
\end{aligned}
}
```

> [!TIP]
> **외우는 방법**\
> **전체 우하단 + 겹치는 좌상단 - 왼쪽 영역 - 위쪽 영역**

적분 영상을 한 번 계산해 두면 사각형 크기와 관계없이 4개의 값만으로 영역 합을 구할 수 있다.

---

## 11. Adaptive Thresholding(적응형 임계처리)

![강의 원본: 적분 영상을 이용한 지역 임계값](assets/05_image_thresholding/11_adaptive_threshold_formula.png)

픽셀 $`(i,j)`$ 주변의 $`s\times s`$ 영역을 $`N(i,j)`$라고 하자.

Global Thresholding은 모든 장소에 같은 기준을 사용하지만 Adaptive Thresholding은 각 픽셀 주변의 밝기를 보고 기준을 새로 만든다.

> [!NOTE]
> **직관적인 예**\
> 같은 흰 종이라도 그림자가 진 부분은 어둡게 촬영된다. 영상 전체에 하나의 임계값을 사용하면 그림자 부분의 글자를 놓칠 수 있다. 각 위치의 주변 평균보다 상대적으로 어두운지를 비교하면 조명 차이가 있어도 글자를 구분할 수 있다.

### 11.1 Bradley 방식의 Spatial Threshold

```math
\boxed{
t(i,j)
=\frac{\operatorname{Sum}_{N(i,j)}}{s\times s}
\times\frac{100-p}{100}
}
```

- $`N(i,j)`$: 픽셀 $`(i,j)`$의 Neighborhood(이웃 영역)
- $`s`$: Window Size(윈도 크기), 강의 예시는 Image Size의 약 $`1/8`$
- $`p`$: Percentage(백분율), 강의 예시는 $`15\%`$

주변 평균을 $`\mu_N(i,j)`$라고 하면 같은 식을 다음처럼 이해할 수 있다.

```math
t(i,j)=\mu_N(i,j)\left(1-\frac{p}{100}\right)
```

$`p=15`$이면:

```math
t(i,j)=0.85\mu_N(i,j)
```

주변 평균이 200이라면 지역 임계값은 다음과 같다.

```math
t(i,j)=0.85\times200=170
```

- 현재 픽셀 밝기가 180이면 $`180>170`$이므로 White(흰색)
- 현재 픽셀 밝기가 150이면 $`150\le170`$이므로 Black(검은색)

### 11.2 픽셀 분류 조건

강의 Pseudocode의 조건은 다음과 같다.

```math
I(i,j)\times\operatorname{count}

\operatorname{sum}\times\frac{100-p}{100}
```

양쪽을 $`\operatorname{count}=s^2`$로 나누면:

```math
\boxed{I(i,j)>t(i,j)}
```

- 조건이 참이면 $`255`$인 White Pixel(흰색 픽셀)
- 조건이 거짓이면 $`0`$인 Black Pixel(검은색 픽셀)

곱셈 형태를 사용하는 이유는 매 픽셀마다 나눗셈하지 않고 정수 연산으로 빠르게 비교할 수 있기 때문이다.

![강의 원본: Adaptive Thresholding 적용 결과](assets/05_image_thresholding/12_adaptive_result.png)

---

## 12. Adaptive Threshold의 변형

![강의 원본: Adaptive Mean과 Adaptive Gaussian 비교](assets/05_image_thresholding/13_adaptive_variants.png)

### 12.1 Adaptive Mean Threshold(적응형 평균 임계값)

```math
\boxed{
t(i,j)=\frac{\operatorname{Sum}_{N(i,j)}}{s\times s}-c
}
```

- 주변 픽셀에 같은 가중치를 적용한다.
- $`c`$: 평균에서 빼는 Constant(상수)

### 12.2 Adaptive Gaussian Threshold(적응형 가우시안 임계값)

```math
\boxed{
t(i,j)=\operatorname{GSum}_{N(i,j)}-c
}
```

- 가까운 픽셀에는 큰 가중치를 적용한다.
- 멀리 있는 픽셀에는 작은 Gaussian Weight(가우시안 가중치)를 적용한다.

### 12.3 Mean과 Gaussian 비교

| 구분 | Adaptive Mean | Adaptive Gaussian |
| --- | --- | --- |
| 주변 픽셀 가중치 | 모두 동일 | 중심에 가까울수록 큼 |
| 계산량 | 비교적 작음 | 비교적 큼 |
| 지역 변화 반영 | 단순 평균 | 중심 주변을 더 중요하게 반영 |

---
