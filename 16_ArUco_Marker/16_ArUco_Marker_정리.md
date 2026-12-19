# 16. ArUco Marker(아루코 마커)

## 0. 전체 흐름 먼저 보기

### 0.1 ArUco 마커로 무엇을 구할까?

ArUco marker(아루코 마커)는 검정 테두리와 흑백 칸으로 만든 정사각형 표식이다. 카메라는 이 표식에서 <strong>어떤 마커인지(ID)</strong>와 <strong>어디에 있고 어떻게 기울어졌는지(Pose)</strong>를 구한다.

| 목표 | 얻는 값 | 쉬운 의미 |
|---|---|---|
| Detection(검출) | 영상의 네 꼭짓점 | 표식이 화면 어디 있는가? |
| Identification(식별) | Marker ID(마커 번호) | 어떤 표식인가? |
| Pose estimation(위치·방향 추정) | Rotation $`R`$, Translation $`t`$ | 카메라를 기준으로 어디에 있고 어떻게 돌아가 있는가? |

### 0.2 검출 → 식별 → 자세 추정

![마커 검출 절차](16_aruco_assets/slide_17.png)

#### Candidates(마커 후보 만들기)

1. **Adaptive thresholding(적응형 임계처리):** 주변 밝기를 기준으로 검정·흰 영역을 나눈다.
2. **Boundary extraction(경계 추출):** 검정 영역의 바깥 윤곽을 따라간다.
3. **Rectangle candidates(사각형 후보):** 네 꼭짓점을 가진 볼록한 사각형을 마커 후보로 고른다.

→ 이 단계에서는 **마커처럼 보이는 사각형**을 찾는다. 실제 마커인지는 아직 모른다.

#### Decision(후보가 실제 마커인지 판단하기)

4. **Squaring(정사각형으로 펴기):** 비스듬한 후보를 정면에서 본 정사각형 모양으로 바꾼다.
5. **Bits extraction(비트 추출):** 내부의 각 칸을 0 또는 1로 읽는다.
6. **Recognition(인식):** Dictionary(사전)의 패턴과 비교해 실제 마커인지 확인하고, ID(식별 번호)와 회전 방향을 정한다.
7. **Fine-tuning(미세 조정):** 확인된 마커의 꼭짓점 위치를 더 정밀하게 다듬는다.

→ 후보의 흑백 무늬를 확인해 **등록된 마커인지 판단하고, 꼭짓점 위치를 다듬는다.**

#### 마커 확인 후: Pose estimation(위치·방향 추정)

8. 마커의 네 꼭짓점, 실제 크기, 카메라 정보를 이용해 **카메라를 기준으로 마커가 어디에 있고 어떻게 기울어져 있는지** 구한다.

> [!IMPORTANT]
> **기억할 연결**\
> **흑백 무늬 → ID와 꼭짓점의 대응 순서**\
> **네 꼭짓점 + 카메라 보정 정보 + 실제 마커 크기 → 위치·방향**

---

### 0.3 수식을 읽을 때 필요한 최소한의 약속

수식은 **어떤 값을 입력받아 무엇을 계산하는지** 먼저 보고 읽는다. 행렬은 여러 계산식을 한꺼번에 묶어 놓은 표라고 생각하면 된다.

| 표기 | 읽는 뜻 | 이 자료에서의 예 |
|---|---|---|
| $`\mathbf p=(x,y,1)^T`$ | 가로로 적은 숫자를 세로로 세운다. $`T`$는 Transpose(전치) | $`\mathbf p=\begin{bmatrix}x\\y\\1\end{bmatrix}`$ |
| $`\sum_{i=1}^N x_i`$ | 1번부터 $`N`$번까지 모두 더한다. | $`x_1+x_2+\cdots+x_N`$ |
| $`\bar x`$ | $`x`$값들의 Mean(평균) | $`(x_1+\cdots+x_N)/N`$ |
| $`\|\mathbf v\|`$ | 벡터의 Length(길이) | $`\|(3,4)^T\|=\sqrt{3^2+4^2}=5`$ |
| $`A^{-1}`$ | $`A`$가 한 변환을 되돌리는 Inverse matrix(역행렬) | $`A^{-1}A=I`$ |
| $`I`$ | 값을 그대로 두는 Identity matrix(단위 행렬) | $`I\mathbf p=\mathbf p`$ |
| $`\sim`$ | 0이 아닌 전체 배율만 다르다. | $`(2,4,2)^T\sim(1,2,1)^T`$ |
| $`\arg\min`$ | 식의 값이 가장 작아지는 입력을 고른다. | 오차를 가장 작게 만드는 $`H`$ 선택 |

**행렬 × 벡터는 한 행씩 계산한다.** 같은 위치끼리 곱한 뒤 더하면 결과의 한 성분이 된다.

```math
\begin{bmatrix}a&b&c\\d&e&f\\g&h&j\end{bmatrix}
\begin{bmatrix}x\\y\\1\end{bmatrix}
=\begin{bmatrix}
a\cdot x+b\cdot y+c\cdot1\\
d\cdot x+e\cdot y+f\cdot1\\
g\cdot x+h\cdot y+j\cdot1
\end{bmatrix}.
```

이 계산법을 3장의 투영, 4장의 방정식 만들기, 5장의 정규화에 똑같이 사용한다.

---

## 1. 마커의 구조와 Dictionary(사전)

### 1.1 검정 테두리와 내부 비트

![ArUco 마커와 QR 코드 비교](16_aruco_assets/slide_05.png)

**그림 읽기:** 왼쪽의 흑백 정사각형들이 여러 크기의 ArUco 마커이고, 오른쪽은 QR code(QR 코드)이다. 여기서 $`4\times4`$, $`6\times6`$은 **마커 내부 데이터 칸의 수**를 뜻한다. 사진 전체의 픽셀 크기나 실제 길이를 뜻하지 않는다.

- **Black border(검정 테두리):** 후보의 외곽을 찾기 쉽게 한다.
- **Binary matrix(이진 행렬):** 내부 칸을 흑백, 즉 0과 1로 읽어 패턴을 구분한다.
- **ID(식별 번호):** 선택한 사전에 등록된 마커를 가리키는 번호이다.

ID는 내부 비트열을 그대로 큰 십진수로 바꾼 값이라고 생각하지 않는다. **사전의 어떤 패턴에 해당하는지**를 나타낸다. 같은 ID라도 사전이 다르면 패턴이 다를 수 있다.

![마커 구조와 사전 표](16_aruco_assets/marker_structure_dictionary.png)

**보충 계산 예시:** 내부가 $`6\times6`$, 테두리 두께가 사방으로 1칸이면:

```math
\text{데이터 비트 수}=6\times6=\boxed{36\text{ bits}}
```

```math
\text{테두리를 포함한 한 변의 칸 수}=6+1+1=\boxed{8}
```

```math
\text{전체 칸 수}=8\times8=64,\qquad
\text{테두리 칸 수}=64-36=28
```

**36비트 데이터**, **한 변 8칸**, **실제 한 변 길이 $`L`$**, **영상 픽셀 수**를 서로 구분한다.

### 1.2 Dictionary(사전) 이름 읽기

Dictionary(사전)는 **마커의 흑백 무늬들을 등록해 놓은 목록**이다.

| Dictionary(사전)      | 내부 데이터 비트 수 | 등록 마커 수 | maxCorrectionBits(최대 정정 비트 수) |
| ------------------- | ----------: | ------: | --------------------------------: |
| DICT_4X4_50         |          16 |      50 |                                 1 |
| DICT_5X5_100        |          25 |     100 |                                 3 |
| DICT_6X6_250        |          36 |     250 |                                 5 |
| DICT_7X7_1000       |          49 |    1000 |                                 6 |
| DICT_ARUCO_ORIGINAL |          25 |    1024 |                                 1 |

`DICT_6X6_250`을 예로 들면:

- **6X6:** 마커 하나의 내부가 6 × 6 = **36칸**이다.
- **250:** 서로 다른 마커 무늬가 **250개 등록**되어 있다.
- **maxCorrectionBits = 5:** 잘못 읽은 내부 비트를 정정할 수 있는 최대 개수가 **5개**이다. 실제 허용 개수는 검출 설정에 따라 달라진다.

36칸 각각을 0 또는 1로 채우면 총 $`2^{36}`$가지 조합을 만들 수 있다. 이 사전은 그중 **서로 구별하기 좋은 무늬 250개를 골라 사용**한다.

> **36 = 마커 하나의 데이터 칸 수 / 250 = 등록된 무늬 수**

### 1.3 Hamming distance(해밍 거리)와 오류 정정

Hamming distance(해밍 거리)는 **같은 위치의 비트를 비교했을 때 다른 칸의 수**이다.

**보충 계산 예시**

| 위치 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 패턴 A | 1 | 0 | 1 | 1 | 0 | 0 |
| 패턴 B | 1 | 1 | 1 | 0 | 0 | 0 |
| 다른가? | 아니오 | 예 | 아니오 | 예 | 아니오 | 아니오 |

```math
d_H(A,B)=0+1+0+1+0+0=\boxed{2}
```

사전의 서로 다른 패턴 사이에서 가장 작은 해밍 거리를 $`d_{\min}`$이라고 하자. $`t`$개까지의 오류를 확실히 정정하려면:

```math
2t<d_{\min}
\quad\Rightarrow\quad
\boxed{t_{\max}=\left\lfloor\frac{d_{\min}-1}{2}\right\rfloor}
```

**왜 2로 나눌까?** 두 패턴 사이에서 양쪽이 각각 $`t`$칸씩 바뀌어도 같은 패턴으로 겹치지 않아야 한다. $`2t=d_{\min}`$이면 어느 쪽인지 모호해질 수 있다.

$`d_{\min}`$과 $`t`$는 비트 개수이므로 정수이다. 따라서 부등식을 한 단계씩 정리하면:

```math
2t<d_{\min}
\quad\Longleftrightarrow\quad
2t\le d_{\min}-1
\quad\Longleftrightarrow\quad
t\le\frac{d_{\min}-1}{2}.
```

마지막 값에 소수 부분이 있으면 그만큼의 비트를 정정할 수는 없으므로 내림한다. 예를 들어 $`d_{\min}=6`$일 때 $`t=3`$은 $`2t=6`$이라 조건을 만족하지 않고, $`t=2`$는 $`2t=4<6`$이라 만족한다.

```math
d_{\min}=11\Rightarrow t_{\max}=\left\lfloor\frac{11-1}{2}\right\rfloor=\boxed{5}
```

```math
d_{\min}=6\Rightarrow t_{\max}=\lfloor2.5\rfloor=\boxed{2}
```

> [!NOTE]
> **오류 정정의 의미**\
> $`\lfloor\ \rfloor`$는 <strong>Floor(내림)</strong>이다. 정정 가능한 비트 수는 정수이다. 실제 검출의 허용 오류 수는 설정에 따라 이론적 최대값보다 적을 수 있다.

### 1.4 왜 실제 크기와 카메라 정보가 필요할까?

ArUco marker(아루코 마커)는 정해진 흑백 패턴을 확인해 ID를 식별하고, 네 꼭짓점으로 위치·방향을 구한다. 검정 테두리와 사전의 패턴을 함께 확인하면 일반적인 사각형을 마커로 잘못 받아들이는 False positive(잘못된 검출)를 줄일 수 있다.

마커가 영상에서 크게 보인다고 실제로 큰 마커인지 가까운 마커인지 바로 알 수는 없다. <strong>실제 마커 한 변 길이 $`L`$</strong>와 <strong>Camera matrix(카메라 내부 행렬)</strong>를 알아야 실제 단위의 위치를 구할 수 있다. 렌즈 왜곡이 있다면 보정 정보도 필요하다.

---

## 2. 마커의 꼭짓점 좌표 정하기

### 2.1 Center origin(중심 원점)

![마커 중심을 원점으로 둔 좌표](16_aruco_assets/slide_09.png)

**그림 읽기:** 빨간 가로 화살표는 $`+x`$, 위쪽 화살표는 $`+y`$이다. 마커 중심이 $`(0,0)`$이고, 실제 한 변 길이가 $`L`$이다. 마커 평면은 $`z=0`$으로 둔다.

| 순서 | 꼭짓점 | 모델 좌표 $`(x,y,z)`$ |
|---|---|---|
| ① | 왼쪽 위 | $`(-L/2,\ L/2,\ 0)`$ |
| ② | 오른쪽 위 | $`(L/2,\ L/2,\ 0)`$ |
| ③ | 오른쪽 아래 | $`(L/2,\ -L/2,\ 0)`$ |
| ④ | 왼쪽 아래 | $`(-L/2,\ -L/2,\ 0)`$ |

**보충 계산 예시:** $`L=4\,\mathrm{cm}`$이면 $`L/2=2\,\mathrm{cm}`$이므로 네 좌표는 $`(-2,2,0)`$, $`(2,2,0)`$, $`(2,-2,0)`$, $`(-2,-2,0)`$이다.

### 2.2 Left-top origin(왼쪽 위 원점)

![왼쪽 위를 원점으로 둔 좌표](16_aruco_assets/slide_10.png)

**그림 읽기:** ①이 $`(0,0)`$이고, 오른쪽이 $`+x`$, <strong>아래쪽이 $`+y`$</strong>이다. 중심 원점 그림과 세로축의 양의 방향도 다르다.

| 순서 | 꼭짓점 | 모델 좌표 $`(x,y,z)`$ |
|---|---|---|
| ① | 왼쪽 위 | $`(0,0,0)`$ |
| ② | 오른쪽 위 | $`(L,0,0)`$ |
| ③ | 오른쪽 아래 | $`(L,L,0)`$ |
| ④ | 왼쪽 아래 | $`(0,L,0)`$ |

중심을 원점으로 잡는 방식과 왼쪽 위를 원점으로 잡는 방식 모두 사용할 수 있다. 단, **모델의 각 꼭짓점과 사진에 찍힌 같은 꼭짓점을 짝지어야 한다.**

- **Model coordinates(모델 좌표) $`(x,y,z)`$:** 실제 마커 위에서 정한 꼭짓점의 위치
- **Image coordinates(영상 좌표) $`(u,v)`$:** 그 꼭짓점이 사진에 찍힌 픽셀 위치

예를 들어 모델 좌표를 **① → ② → ③ → ④** 순서로 입력했다면, 영상 좌표도 **같은 꼭짓점의 ① → ② → ③ → ④** 순서로 입력해야 한다. 좌표의 숫자가 같아야 한다는 뜻은 아니다.

마커를 돌려 찍으면 **원래 ①번 꼭짓점이 사진에서는 오른쪽 아래에 보일 수도 있다.** 따라서 사진의 왼쪽 위 점을 무조건 ①번으로 정하면 안 된다. 내부 무늬로 ID(식별 번호)와 회전 방향을 확인하여 원래의 꼭짓점 번호를 맞춘다.

> [!IMPORTANT]
> **핵심**\
> **모델의 ①번 ↔ 사진에 찍힌 동일한 ①번**처럼 짝을 맞춘다. 잘못 짝지으면 마커의 위치·방향도 잘못 계산될 수 있다.

> [!IMPORTANT]
> **영상 좌표와 모델 좌표 구분**\
> $`(x,y,z)`$는 실제 마커 위의 좌표, $`(u,v)`$는 사진의 픽셀 좌표이다. $`L`$을 m로 넣으면 뒤에서 얻는 이동 $`t`$도 m 기준이고, cm로 넣으면 cm 기준이다.

---

## 3. 3차원 투영식에서 Homography(호모그래피)로

### 3.1 Pose(자세)는 위치와 방향을 함께 뜻한다

PnP(Perspective-n-Point, 3차원 점과 영상점으로 자세 찾기)는 **알고 있는 3차원 점과 대응 영상점**으로 $`R,t`$를 구하는 문제이다. 자세를 구하는 방법에는 DLT(직접 선형 변환), P3P+RANSAC(세 점 기반 자세 추정과 이상치 제거), Iterative PnP(반복적으로 오차를 줄이는 자세 추정), EPnP(효율적인 자세 추정) 등이 있다. 여기서는 평면 마커의 Homography(호모그래피)를 DLT로 구하고, 그 결과에서 회전과 이동을 복원한다.

```math
\boxed{\mathbf X_c=R\mathbf X_w+t}
```

- $`\mathbf X_w`$: 마커 좌표계의 3차원 점
- $`\mathbf X_c`$: 같은 점을 카메라 좌표계로 표현한 것
- $`R`$: Rotation matrix(회전 행렬), $`3\times3`$
- $`t`$: Translation vector(이동 벡터), $`3\times1`$

이 식에서 얻는 것은 **마커 좌표→카메라 좌표 변환**이다. 반대 변환이 필요하면 역변환해야 한다.

식을 말로 읽으면 **마커 기준 점을 $`R`$로 회전시킨 다음, $`t`$만큼 옮겨 카메라 기준 좌표로 표현한다**는 뜻이다. 곱셈과 덧셈을 실제로 풀면:

```math
\begin{bmatrix}X_c\\Y_c\\Z_c\end{bmatrix}
=\begin{bmatrix}
r_{11}x+r_{12}y+r_{13}z+t_x\\
r_{21}x+r_{22}y+r_{23}z+t_y\\
r_{31}x+r_{32}y+r_{33}z+t_z
\end{bmatrix}.
```

$`r_{12}`$는 $`R`$의 **1행 2열 숫자**를 뜻한다. 예를 들어 $`R=I`$이고 $`t=(1,2,3)^T`$이면 $`(x,y,z)`$는 $`(x+1,y+2,z+3)`$으로 표현된다. 마커 원점 $`(0,0,0)`$을 넣으면 바로 $`t`$가 나오므로, $`t`$는 카메라 기준으로 본 **마커 원점의 위치**이다.

### 3.2 일반적인 3D→2D 투영

![3차원 점을 영상에 투영](16_aruco_assets/slide_12.png)

**그림 읽기:** $`C`$는 카메라 중심, 오른쪽의 $`M`$은 3차원 점, 영상면의 $`m`$은 그 점이 사진에 찍힌 위치이다. $`R,t`$는 3차원 점을 카메라 기준으로 바꾸고, $`K`$는 픽셀 좌표로 바꾸는 역할을 한다.

```math
\boxed{\eta\begin{bmatrix}u\\v\\1\end{bmatrix}
=K\begin{bmatrix}R&t\end{bmatrix}
\begin{bmatrix}x\\y\\z\\1\end{bmatrix}}
```

```math
K=\begin{bmatrix}
\alpha&\gamma&u_0\\
0&\beta&v_0\\
0&0&1
\end{bmatrix},\qquad
R=\begin{bmatrix}\mathbf r_1&\mathbf r_2&\mathbf r_3\end{bmatrix}
```

| 기호 | 뜻 |
|---|---|
| $`\alpha,\beta`$ | 가로·세로 방향의 초점거리 성분(픽셀 단위) |
| $`\gamma`$ | Skew(두 영상축의 비직교성을 나타내는 항) |
| $`(u_0,v_0)`$ | Principal point(주점) |
| $`\eta`$ | Homogeneous scale(동차좌표의 비례 배율) |

**$`\eta`$는 동차좌표의 비례 배율**이다. 뒤에서 사용하는 좌표 정규화 배율 $`s_n`$과는 역할이 다르다. 동차좌표는 **마지막 성분으로 나누어 실제 좌표를 읽는 표현**이다.

**긴 투영식을 두 단계로 나누기**

① 먼저 $`[R\ t](x,y,z,1)^T`$를 계산한다. 마지막의 1 덕분에 $`t`$가 더해진다.

```math
\begin{bmatrix}R&t\end{bmatrix}
\begin{bmatrix}x\\y\\z\\1\end{bmatrix}
=R\begin{bmatrix}x\\y\\z\end{bmatrix}+t
=\begin{bmatrix}X_c\\Y_c\\Z_c\end{bmatrix}.
```

② 카메라 좌표에 $`K`$를 곱하고 마지막 성분으로 나눈다.

```math
K\begin{bmatrix}X_c\\Y_c\\Z_c\end{bmatrix}
=\begin{bmatrix}
\alpha X_c+\gamma Y_c+u_0Z_c\\
\beta Y_c+v_0Z_c\\Z_c
\end{bmatrix}
=\eta\begin{bmatrix}u\\v\\1\end{bmatrix}.
```

세 번째 성분을 비교하면 이 투영식에서 $`\eta=Z_c`$이다. 따라서 $`Z_c\ne0`$일 때:

```math
\boxed{u=\alpha\frac{X_c}{Z_c}+\gamma\frac{Y_c}{Z_c}+u_0,
\qquad v=\beta\frac{Y_c}{Z_c}+v_0}.
```

**깊이 $`Z_c`$로 나누기 → 초점거리 성분으로 픽셀 크기 맞추기 → 주점 더하기**이다. 같은 $`X_c,Y_c`$에서 깊이가 커지면 주점으로부터의 거리는 작아진다.

> [!NOTE]
> **보충 계산: 숫자로 투영식 읽기**\
> $`\gamma=0`$, $`\alpha=\beta=800`$, $`(u_0,v_0)=(320,240)`$, 카메라 좌표가 $`(1,2,4)`$라고 하자.
>
> ```math
> u=800(1/4)+320=200+320=520
> ```
>
> ```math
> v=800(2/4)+240=400+240=640
> ```
>
> 같은 계산을 행렬로 하면 $`(2080,2560,4)^T`$가 나오고, 마지막 성분 4로 나누어 $`(520,640)`$을 얻는다.

### 3.3 평면 마커에서는 왜 $`\mathbf r_3`$가 사라질까?

![마커 평면과 카메라 관계](16_aruco_assets/plane_projection_diagram.png)

마커 위의 모든 점은 $`z=0`$이다. 행렬 곱을 열벡터별로 풀면:

```math
\begin{bmatrix}\mathbf r_1&\mathbf r_2&\mathbf r_3&t\end{bmatrix}
\begin{bmatrix}x\\y\\0\\1\end{bmatrix}
=x\mathbf r_1+y\mathbf r_2+0\mathbf r_3+t
```

따라서:

```math
\eta\begin{bmatrix}u\\v\\1\end{bmatrix}
=K\begin{bmatrix}\mathbf r_1&\mathbf r_2&t\end{bmatrix}
\begin{bmatrix}x\\y\\1\end{bmatrix}
```

```math
\boxed{H\ \sim\ K\begin{bmatrix}\mathbf r_1&\mathbf r_2&t\end{bmatrix}}
```

$`\sim`$는 전체에 같은 0이 아닌 배율을 곱해도 같은 투영을 나타낸다는 뜻이다. $`H`$는 **평면의 2차원 좌표를 영상의 2차원 좌표에 연결하는 $`3\times3`$ 행렬**이다.

**행렬 크기 확인:** $`H`$는 $`3\times3`$, 평면점의 동차좌표 $`(x,y,1)^T`$는 $`3\times1`$이므로 결과는 $`3\times1`$이다.

$`z=0`$이라서 사라지는 것은 **$`z\mathbf r_3`$ 항**이다. 마커의 회전 자체가 없어지거나 $`\mathbf r_3`$가 영벡터가 되는 것은 아니다. 계산에 남는 $`\mathbf r_1,\mathbf r_2,t`$ 세 열을 묶으면 $`3\times3`$이고, 여기에 $`K`$를 곱한 것도 $`3\times3`$이다. 그래서 이 전체를 $`H`$ 하나로 묶을 수 있다.

### 3.4 실제 픽셀 좌표는 마지막 성분으로 나눈다

```math
\begin{bmatrix}q_1\\q_2\\q_3\end{bmatrix}
=H\begin{bmatrix}x\\y\\1\end{bmatrix}
\quad\Rightarrow\quad
\boxed{u=q_1/q_3,\quad v=q_2/q_3}
```

**보충 계산 예시**

```math
H=\begin{bmatrix}2&0&10\\0&3&20\\0.1&0&1\end{bmatrix},\quad
(x,y)=(2,1)
```

```math
H\begin{bmatrix}2\\1\\1\end{bmatrix}
=\begin{bmatrix}2(2)+0(1)+10(1)\\0(2)+3(1)+20(1)\\0.1(2)+0(1)+1(1)\end{bmatrix}
=\begin{bmatrix}14\\23\\1.2\end{bmatrix}
```

```math
u=14/1.2=\boxed{35/3},\qquad v=23/1.2=\boxed{115/6}
```

마지막 $`1.2`$는 영상 좌표가 아니라 위의 두 성분을 나눌 때 사용하는 동차좌표 성분이다.

**왜 마지막 숫자로 나누는가?** 동차좌표 식은 $`(q_1,q_2,q_3)^T=\eta(u,v,1)^T`$이므로 세 번째 줄에서 $`q_3=\eta`$이다. 첫 두 줄 $`q_1=\eta u`$, $`q_2=\eta v`$를 각각 $`\eta`$로 나누면 된다.

따라서 $`(14,23,1.2)^T`$와 그 전체에 2를 곱한 $`(28,46,2.4)^T`$는 같은 픽셀을 나타낸다.

```math
\frac{28}{2.4}=\frac{14}{1.2},\qquad
\frac{46}{2.4}=\frac{23}{1.2}.
```

이 때문에 $`H`$ 전체에 같은 0이 아닌 수를 곱해도 결과 픽셀은 같다. $`q_3=0`$이면 이 나눗셈으로 유한한 픽셀 좌표를 얻을 수 없다.

### 3.5 Lens distortion(렌즈 왜곡) 보정과 구분하기

렌즈 왜곡을 보정하는 Division model(나눗셈 형태의 왜곡 모델)은 주점을 기준으로 한 좌표를 다음처럼 조정한다.

```math
D=1+k_1r_d^2+k_2r_d^4
```

```math
\boxed{u=\frac{u_d-u_0}{D}+u_0,\qquad
v=\frac{v_d-v_0}{D}+v_0}
```

$`u_d,v_d`$는 왜곡된 영상 좌표, $`u,v`$는 이 모델로 보정한 좌표이다. $`k_1,k_2`$와 반경 좌표의 정의는 카메라 보정에서 정한 기준을 따라야 한다. 호모그래피는 **직선이 렌즈 때문에 휘는 왜곡까지 한꺼번에 표현하는 행렬이 아니다.**

가로 식은 세 동작이다. **$`u_0`$를 빼서 주점 기준 거리로 바꾸기 → $`D`$로 나누어 거리 보정하기 → $`u_0`$를 더해 영상 좌표로 돌아오기**이다. 세로도 $`v_0`$를 기준으로 똑같이 계산한다. $`D=1`$이면 빼고 더한 값이 상쇄되어 좌표가 그대로이다.

**보충 계산 예시:** $`D=1.1`$, $`(u_d,v_d)=(430,350)`$, $`(u_0,v_0)=(320,240)`$이면:

```math
u=\frac{430-320}{1.1}+320=100+320=\boxed{420}
```

```math
v=\frac{350-240}{1.1}+240=100+240=\boxed{340}
```

---

## 4. DLT(직접 선형 변환)로 호모그래피 구하기

여기서는 앞에서 사용한 **Homography(호모그래피) $`H`$를 어떻게 구하는지** 알아본다. 3장에서는 $`H`$가 주어졌을 때 점을 옮겼다. 여기서는 반대로 **대응점들을 알고 있을 때 $`H`$를 찾는다.**

**4장은 $`H`$를 구하는 원리, 5장은 그 계산을 더 안정적으로 하는 방법**이다. 얻은 $`H`$는 6장의 위치·방향 추정과 7.4의 Squaring(정사각형으로 펴기)에 연결된다.

### 4.1 아는 것과 찾을 것

- **아는 것:** 마커 위의 좌표 $`(x,y)`$와 대응하는 영상 좌표 $`(u,v)`$.
- **찾을 것:** $`H`$의 원소들.

```math
H=\begin{bmatrix}a&b&c\\d&e&f\\g&h&j\end{bmatrix},\qquad
\mathbf h=\begin{bmatrix}a&b&c&d&e&f&g&h&j\end{bmatrix}^{T}
```

이 절에서는 점 번호 $`i`$와 구분하기 위해 $`H`$의 마지막 원소를 $`j`$로 쓴다. $`\mathbf h`$는 $`H`$의 9개 원소를 행 순서대로 나열한 벡터이다.

여기서 **$`H`$와 $`\mathbf h`$는 같은 숫자들을 다른 모양으로 적은 것**이다. $`H`$는 점을 변환하기 편한 $`3\times3`$ 배열이고, $`\mathbf h`$는 미지수들을 한꺼번에 풀기 편한 $`9\times1`$ 배열이다. 새로 구할 숫자가 9개 더 생기는 것이 아니다.

원소는 9개이지만 전체 배율 하나는 의미가 없으므로 **Degrees of freedom(자유도)는 8**이다. 점 하나에서 독립 방정식이 2개씩 나오므로 **퇴화하지 않은 최소 네 대응점**이 필요하다. 네 점이 한 직선에 몰리는 경우 등은 피해야 한다.

네 점이 필요한 숫자 관계는 $`8\div2=4`$이다. 예를 들어 $`H`$와 $`2H`$는 같은 변환이므로 원소 9개를 모두 독립적으로 정할 필요는 없다. 전체 배율 한 가지를 제외한 8개의 조건이 필요하고, 점 한 쌍에서 가로·세로 조건 두 개를 얻는다.

### 4.2 점 한 쌍에서 두 식 만들기: 곱셈부터 전개

```math
\eta\begin{bmatrix}u\\v\\1\end{bmatrix}
=\begin{bmatrix}ax+by+c\\dx+ey+f\\gx+hy+j\end{bmatrix}
```

세 번째 줄에서 $`\eta=gx+hy+j`$이다. 이를 위 두 줄에 넣으면:

```math
u(gx+hy+j)=ax+by+c
```

```math
v(gx+hy+j)=dx+ey+f
```

모든 항을 왼쪽으로 옮긴다.

```math
ax+by+c-ugx-uhy-uj=0
```

```math
dx+ey+f-vgx-vhy-vj=0
```

**첫 식에서 계수 한 줄을 만드는 과정**

```math
ax+by+c-ugx-uhy-uj
=x\,a+y\,b+1\,c+0\,d+0\,e+0\,f
+(-ux)\,g+(-uy)\,h+(-u)\,j.
```

예를 들어 $`-ugx=(-ux)g`$이므로 미지수 $`g`$ 앞의 계수는 $`-ux`$이다. $`u,x`$는 알고 있는 좌표이기 때문에 이 둘의 곱도 아는 숫자이다. <strong>좌표끼리 곱한 항이 있어도, 구하려는 미지수끼리 곱하는 항은 없으므로 Linear equation(선형 방정식)</strong>이다.

각 미지수의 계수를 행으로 모으면:

```math
\boxed{
\begin{bmatrix}
x&y&1&0&0&0&-ux&-uy&-u\\
0&0&0&x&y&1&-vx&-vy&-v
\end{bmatrix}\mathbf h=\mathbf0}
```

**보충 계산 예시:** $`(x,y)=(1,2)`$가 $`(u,v)=(5,7)`$에 대응하면:

```math
\begin{bmatrix}
1&2&1&0&0&0&-5&-10&-5\\
0&0&0&1&2&1&-7&-14&-7
\end{bmatrix}\mathbf h=\mathbf0
```

예를 들어 첫 줄의 $`-uy=-5(2)=-10`$, 둘째 줄의 $`-vy=-7(2)=-14`$이다. 이 두 줄만으로 전체 $`H`$를 구할 수는 없으며, 다른 대응점의 줄도 이어 붙인다.

### 4.3 외적으로 배율을 없애고 방정식 세 줄 만들기

입력점은 $`\mathbf p=(x,y,1)^T`$, 대응 영상점은 $`\mathbf p'=(u,v,1)^T`$로 쓴다. $`(x,y)`$는 마커 평면의 좌표이고, $`(u,v)`$는 그 점이 사진에 찍힌 좌표이다.

```math
H\mathbf p=\eta\mathbf p'
```

양쪽은 크기가 같을 필요 없이 **서로 비례하는 벡터**이다. Cross product(외적)는 평행한 두 벡터에 대해 0이므로 다음과 같이 쓴다. 이 방법은 점마다 달라지는 배율 $`\eta`$를 방정식에서 없애 준다.

```math
\mathbf p'\times(H\mathbf p)=\mathbf0
```

행렬 곱의 세 성분을 $`q_1=ax+by+c`$, $`q_2=dx+ey+f`$, $`q_3=gx+hy+j`$라고 쓰면:

```math
\begin{bmatrix}u\\v\\1\end{bmatrix}
\times\begin{bmatrix}q_1\\q_2\\q_3\end{bmatrix}
=\begin{bmatrix}vq_3-q_2\\q_1-uq_3\\uq_2-vq_1\end{bmatrix}
=\mathbf0
```

**$`\operatorname{Skew}(\mathbf p')`$는 무엇일까?** 외적 계산을 행렬 곱으로 적은 것이다. 새로운 변환을 추가하는 것이 아니다.

```math
\operatorname{Skew}(\mathbf p')=
\begin{bmatrix}0&-1&v\\1&0&-u\\-v&u&0\end{bmatrix}
```

```math
\operatorname{Skew}(\mathbf p')
\begin{bmatrix}q_1\\q_2\\q_3\end{bmatrix}
=\begin{bmatrix}
0q_1-q_2+vq_3\\
q_1+0q_2-uq_3\\
-vq_1+uq_2+0q_3
\end{bmatrix}
```

**왜 아래 계수 행렬이 나오는지 한 줄씩 전개하면:**

```math
\begin{aligned}
vq_3-q_2
&=v(gx+hy+j)-(dx+ey+f)\\
&=-dx-ey-f+vgx+vhy+vj,\\[2pt]
q_1-uq_3
&=(ax+by+c)-u(gx+hy+j)\\
&=ax+by+c-ugx-uhy-uj,\\[2pt]
uq_2-vq_1
&=u(dx+ey+f)-v(ax+by+c)\\
&=-vax-vby-vc+udx+uey+uf.
\end{aligned}
```

각 식에서 $`a,b,c,d,e,f,g,h,j`$의 계수를 이 순서로 모은다. 없는 미지수의 계수는 0이다. 예를 들어 첫째 식에는 $`a,b,c`$가 없으므로 첫 세 칸이 0이다.

이를 $`\mathbf h`$의 계수로 모으면 다음 세 줄의 행렬이 된다.

```math
A_k=\begin{bmatrix}
0&0&0&-x&-y&-1&vx&vy&v\\
x&y&1&0&0&0&-ux&-uy&-u\\
-vx&-vy&-v&ux&uy&u&0&0&0
\end{bmatrix}
```

위에서 구한 두 줄과 순서·부호가 달라도 같은 제약이다. $`E_1=vq_3-q_2`$, $`E_2=q_1-uq_3`$라고 하면 세 번째 식은:

```math
-uE_1-vE_2
=-u(vq_3-q_2)-v(q_1-uq_3)
```

```math
=-uvq_3+uq_2-vq_1+vuq_3
=uq_2-vq_1
```

따라서 **세 번째 줄은 앞 두 줄로 만들 수 있어 독립 식은 2개**이다. 모든 점의 $`A_k`$를 위아래로 쌓아 $`A\mathbf h=\mathbf0`$을 만든다.

여기서 계수 한 줄은 $`1\times9`$의 행벡터이고, $`\mathbf h`$는 $`9\times1`$의 열벡터이다. 따라서 각 줄과 $`\mathbf h`$를 곱하면 스칼라 방정식 하나가 된다.

**점 여러 개의 방정식 모으기:** 점마다 $`A_k`$는 다르지만, 찾는 $`\mathbf h`$는 모두 같다.

```math
A_1\mathbf h=\mathbf0,\quad A_2\mathbf h=\mathbf0,\quad\cdots
\quad\Longrightarrow\quad
\underbrace{\begin{bmatrix}A_1\\A_2\\\vdots\\A_N\end{bmatrix}}_{A}
\mathbf h=\mathbf0
```

점마다 외적에서 얻은 세 줄을 쓰면 $`A`$는 $`3N\times9`$이다. 독립적인 두 줄만 골라 쓰면 $`2N\times9`$이다. **세 줄을 쌓아도 점 한 쌍이 주는 독립 조건은 두 개**라는 점은 같다.

### 4.4 네 점에서 호모그래피를 손으로 계산하는 예시

> [!NOTE]
> **보충 계산 예시: 중간 과정을 펼쳐 보기**\
> 모델의 네 점 $`(0,0),(1,0),(1,1),(0,1)`$이 영상의 $`(10,20),(12,20),(12,23),(10,23)`$에 대응한다고 하자. 이 예시에서는 $`j=1`$로 둘 수 있다.
>
> ```math
> u=\frac{ax+by+c}{gx+hy+1},\qquad v=\frac{dx+ey+f}{gx+hy+1}
> ```
>
> <strong>① $`(0,0)\to(10,20)`$</strong>에서 $`c=10,f=20`$이다.
>
> <strong>② $`(1,0)\to(12,20)`$</strong>을 대입한다.
>
> ```math
> a+10=12(g+1)\Rightarrow a=2+12g
> ```
>
> ```math
> d+20=20(g+1)\Rightarrow d=20g
> ```
>
> <strong>③ $`(0,1)\to(10,23)`$</strong>을 대입한다.
>
> ```math
> b+10=10(h+1)\Rightarrow b=10h
> ```
>
> ```math
> e+20=23(h+1)\Rightarrow e=3+23h
> ```
>
> <strong>④ $`(1,1)\to(12,23)`$</strong>에 지금까지의 식을 대입한다.
>
> ```math
> a+b+10=12(g+h+1)
> ```
>
> ```math
> 2+12g+10h+10=12g+12h+12
> ```
>
> ```math
> 10h=12h\Rightarrow h=0
> ```
>
> 같은 점의 세로 좌표에서도 식을 세운다.
>
> ```math
> d+e+20=23(g+h+1)
> ```
>
> ```math
> 20g+3+23h+20=23g+23h+23
> ```
>
> ```math
> 20g=23g\Rightarrow g=0
> ```
>
> 따라서 $`a=2,b=0,c=10,d=0,e=3,f=20,g=0,h=0,j=1`$이다.
>
> ```math
> \boxed{H=\begin{bmatrix}2&0&10\\0&3&20\\0&0&1\end{bmatrix}}
> ```
>
> 실제로 $`(1,1)`$을 넣으면 $`(u,v)=(2+10,3+20)=(12,23)`$이 된다. 일반적인 호모그래피에서는 $`j=0`$도 가능하므로 항상 $`j=1`$로 고정할 수 있는 것은 아니다.

---

## 5. Normalized DLT(좌표를 정규화한 DLT)

Normalized DLT(정규화한 DLT)는 **4장의 DLT 앞뒤에 좌표를 정규화하고 복원하는 계산을 붙인 방법**이다. 실제 순서는 좌표 정규화 → 정규화 좌표로 DLT·SVD → 원래 좌표로 복원이다.

### 5.1 왜 좌표를 정규화할까?

![평균을 빼고 평균 거리를 맞추는 좌표 정규화](16_aruco_assets/slide_34.png)

모델 좌표는 작은 길이인데 영상 좌표는 수백·수천 픽셀일 수 있다. 큰 수와 작은 수가 섞이면 계산 오차가 커질 수 있어, **양쪽 좌표를 각각 평균 중심으로 옮기고 크기를 맞춘 다음** $`H`$를 계산한다.

예를 들어 4.2의 계수 행렬에는 $`x`$뿐 아니라 $`ux`$도 들어간다. $`x=100`$, $`u=1000`$이면 $`ux=100000`$인데, 같은 행에는 상수 1도 있다. 이처럼 원소들의 크기가 크게 벌어지는 것을 줄이려는 것이다. 정규화는 **점의 대응을 바꾸거나 영상을 흐리게 하는 작업이 아니라, 계산용 좌표 기준을 바꾸는 작업**이다.

정규화의 목표는 중심을 원점으로 옮긴 뒤, 각 점에서 원점까지의 **거리들을 평균한 값**을 $`\sqrt2`$로 맞추는 것이다. 먼저 각 거리의 제곱근을 구하고 그 값들을 평균한다.

### 5.2 정규화 행렬 만들기

점이 $`N`$개이면 평균은:

```math
\bar x=\frac1N\sum_i x_i,\qquad \bar y=\frac1N\sum_i y_i
```

평균을 빼서 중심을 원점으로 옮긴다.

```math
x_i'=x_i-\bar x,\qquad y_i'=y_i-\bar y
```

각 점의 원점까지 거리와 그 평균을 구한다.

```math
d_i=\sqrt{x_i'^2+y_i'^2},\qquad \bar d=\frac{d_1+\cdots+d_N}{N}
```

정규화 배율을 $`s_n`$으로 쓰면:

```math
\bar d\,s_n=\sqrt2
\Rightarrow\boxed{s_n=\frac{\sqrt2}{\bar d}=\frac{N\sqrt2}{\sum_i d_i}}
```

최종 좌표는 $`\hat x_i=s_n(x_i-\bar x)`$, $`\hat y_i=s_n(y_i-\bar y)`$이다. 행렬로 쓰면:

```math
\boxed{
\begin{bmatrix}\hat x\\\hat y\\1\end{bmatrix}
=T\begin{bmatrix}x\\y\\1\end{bmatrix},\qquad
T=\begin{bmatrix}s_n&0&-s_n\bar x\\0&s_n&-s_n\bar y\\0&0&1\end{bmatrix}}
```

첫 줄은 $`s_nx-s_n\bar x`$, 둘째 줄은 $`s_ny-s_n\bar y`$를 만드는 식이다. 모든 점이 한곳이면 $`\bar d=0`$이므로 이 정규화와 호모그래피 추정을 진행할 수 없다.

**정규화 행렬이 이 모양이 되는 이유**

목표 계산은 $`\hat x=s_n(x-\bar x)=s_nx-s_n\bar x`$이다. 행렬 곱의 첫 행이 이 계산이 되도록 계수를 $`s_n,0,-s_n\bar x`$로 놓는다. $`y`$도 같은 원리이다.

```math
T\begin{bmatrix}x\\y\\1\end{bmatrix}
=\begin{bmatrix}
s_nx+0y+(-s_n\bar x)\cdot1\\
0x+s_ny+(-s_n\bar y)\cdot1\\
0x+0y+1\cdot1
\end{bmatrix}
=\begin{bmatrix}s_n(x-\bar x)\\s_n(y-\bar y)\\1\end{bmatrix}.
```

정규화 배율의 두 표기도 분수 계산을 풀면 같은 식이다.

```math
s_n=\frac{\sqrt2}{\bar d}
=\frac{\sqrt2}{(d_1+\cdots+d_N)/N}
=\sqrt2\cdot\frac{N}{d_1+\cdots+d_N}.
```

**왜 평균을 빼면 중심이 원점일까?** $`\sum_i x_i=N\bar x`$이므로:

```math
\frac1N\sum_i(x_i-\bar x)
=\frac1N\left(\sum_i x_i-N\bar x\right)=0.
```

$`y`$도 같은 계산으로 평균이 0이 된다. 그다음 모든 거리에 같은 $`s_n`$을 곱하면 평균 거리도 $`s_n\bar d=\sqrt2`$가 된다.

여기서 $`\sqrt2`$는 **2차원 좌표의 평균 거리를 일정하게 맞추는 기준값**이다. 모든 점의 거리가 반드시 $`\sqrt2`$여야 한다는 뜻은 아니다. 아래 정사각형 예시는 네 점의 거리가 같아서 각각도 $`\sqrt2`$가 된다.

### 5.3 숫자로 정규화하기

**보충 계산 예시:** $`(0,0),(4,0),(4,4),(0,4)`$.

```math
\bar x=\frac{0+4+4+0}{4}=2,\qquad
\bar y=\frac{0+0+4+4}{4}=2
```

평균을 뺀 좌표는 $`(-2,-2),(2,-2),(2,2),(-2,2)`$이다. 네 점의 거리는 모두:

```math
d_i=\sqrt{2^2+2^2}=\sqrt8=2\sqrt2
```

```math
\bar d=\frac{4(2\sqrt2)}4=2\sqrt2,\qquad
s_n=\frac{\sqrt2}{2\sqrt2}=\boxed{\frac12}
```

따라서:

```math
T_M=\begin{bmatrix}1/2&0&-1\\0&1/2&-1\\0&0&1\end{bmatrix}
```

예를 들어 $`(4,0)`$을 넣으면:

```math
T_M\begin{bmatrix}4\\0\\1\end{bmatrix}
=\begin{bmatrix}(1/2)4-1\\(1/2)0-1\\1\end{bmatrix}
=\begin{bmatrix}1\\-1\\1\end{bmatrix}
```

정규화된 네 점은 $`(\pm1,\pm1)`$이므로 평균은 원점이고, 원점까지 거리는 모두 $`\sqrt2`$이다.

### 5.4 정규화한 뒤에는 원래 좌표로 돌아와야 한다

![정규화 전후 호모그래피 관계](16_aruco_assets/slide_35.png)

$`M`$은 모델 점, $`F`$는 대응 영상점이다. 양쪽을 각각 정규화하면:

```math
M_n=T_MM,\qquad F_n=T_FF,\qquad F_n\sim H_nM_n
```

여기서 $`M,F`$는 각각 $`(x,y,1)^T`$, $`(u,v,1)^T`$ 형태의 점이다. $`T_M,T_F`$는 양쪽 점 집합에서 **각각** 구한다. 두 집합의 평균과 크기가 보통 다르므로 같은 정규화 행렬을 무조건 함께 쓰지 않는다.

정규화한 점들로 4장의 $`A`$를 만들고 SVD를 적용하면 $`H_n`$을 얻는다. 따라서 $`H_n`$은 원래 좌표가 아니라 **정규화 좌표 사이의 변환**이다.

이를 $`F_n\sim H_nM_n`$에 대입한다.

```math
T_FF\sim H_nT_MM
```

양변 왼쪽에 $`T_F^{-1}`$을 곱한다.

역행렬은 $`T_F^{-1}T_F=I`$가 되도록 정의한 행렬이다. 따라서 왼쪽은 다음처럼 원래 점 $`F`$만 남는다.

```math
T_F^{-1}(T_FF)=(T_F^{-1}T_F)F=IF=F.
```

오른쪽의 행렬 순서는 바꾸지 않고 그대로 왼쪽에 붙인다. 행렬 곱은 보통 순서를 바꾸면 다른 계산이 된다.

```math
F\sim T_F^{-1}H_nT_MM
\quad\Rightarrow\quad
\boxed{H\sim T_F^{-1}H_nT_M}
```

**왜 $`T_M`$은 그대로, $`T_F`$는 역행렬일까?** 입력점은 먼저 계산용 좌표로 옮겨야 하므로 $`T_M`$을 적용한다. 출력점은 계산용 좌표에서 원래 픽셀 좌표로 되돌려야 하므로 $`T_F^{-1}`$을 적용한다. 행렬은 **오른쪽에 있는 것부터** 점에 작용한다.

```math
\underbrace{T_F^{-1}}_{\text{출력 정규화 해제}}
\underbrace{H_n}_{\text{정규화 좌표끼리 연결}}
\underbrace{T_M}_{\text{입력 정규화}}
M
```

**$`T^{-1}`$도 좌표식에서 직접 만들 수 있다.** $`\hat x=s_n(x-\bar x)`$를 $`x`$에 대해 정리한다.

```math
\frac{\hat x}{s_n}=x-\bar x
\quad\Rightarrow\quad x=\frac{\hat x}{s_n}+\bar x.
```

$`y=\hat y/s_n+\bar y`$도 같은 방법으로 얻으므로:

```math
T^{-1}=\begin{bmatrix}1/s_n&0&\bar x\\0&1/s_n&\bar y\\0&0&1\end{bmatrix}.
```

즉 **곱했던 배율로 나누고, 뺐던 평균을 다시 더한다.** 아래 예시의 $`T_F^{-1}`$도 이 식에 $`s_n=1/4`$, $`(\bar u,\bar v)=(14,24)`$를 넣은 것이다.

**오른쪽부터 읽기:** 모델 좌표 정규화 → 정규화 좌표 사이의 변환 → 영상 정규화 해제.

> [!NOTE]
> **보충 계산 예시: 역변환까지 행렬 곱 확인**\
> 모델 점 $`(0,0),(4,0),(4,4),(0,4)`$가 영상의 $`(10,20),(18,20),(18,28),(10,28)`$에 대응한다.
>
> 모델의 평균은 $`(2,2)`$, 배율은 $`1/2`$이므로:
>
> ```math
> T_M=\begin{bmatrix}1/2&0&-1\\0&1/2&-1\\0&0&1\end{bmatrix}
> ```
>
> 영상의 평균은 $`((10+18+18+10)/4,(20+20+28+28)/4)=(14,24)`$이다. 평균에서 각 점까지의 거리는 $`\sqrt{4^2+4^2}=4\sqrt2`$이므로 배율은 $`\sqrt2/(4\sqrt2)=1/4`$이다.
>
> ```math
> T_F=\begin{bmatrix}1/4&0&-7/2\\0&1/4&-6\\0&0&1\end{bmatrix},\qquad T_F^{-1}=\begin{bmatrix}4&0&14\\0&4&24\\0&0&1\end{bmatrix}
> ```
>
> 양쪽 정규화 좌표가 같은 $`(\pm1,\pm1)`$이므로 $`H_n=I`$이다.
>
> ```math
> H=T_F^{-1}IT_M=\begin{bmatrix}4&0&14\\0&4&24\\0&0&1\end{bmatrix}\begin{bmatrix}1/2&0&-1\\0&1/2&-1\\0&0&1\end{bmatrix}
> ```
>
> ```math
> H=\begin{bmatrix}4(1/2)&0&4(-1)+14\\0&4(1/2)&4(-1)+24\\0&0&1\end{bmatrix}=\boxed{\begin{bmatrix}2&0&10\\0&2&20\\0&0&1\end{bmatrix}}
> ```
>
> 즉 원래 좌표에서 가로·세로 2배 후 $`(10,20)`$을 더하는 변환이다.

---

### 5.5 정규화부터 호모그래피 복원까지 계산 순서

| 순서 | 계산 | 얻는 것 |
|---|---|---|
| ① | 대응 모델 점과 영상점을 준비한다. | $`(x_i,y_i)\leftrightarrow(u_i,v_i)`$ |
| ② | 양쪽 점의 평균과 평균 거리를 각각 구한다. | $`T_M,T_F`$ |
| ③ | $`M_n=T_MM`$, $`F_n=T_FF`$를 계산한다. | 정규화한 대응점 |
| ④ | 정규화한 좌표로 4.2 또는 4.3의 계수 행렬을 만들고 쌓는다. | $`A`$ |
| ⑤ | $`A=U\Sigma V^T`$에서 $`V`$의 마지막 열을 고른다. | $`\mathbf h_n`$ |
| ⑥ | 9개 원소를 행 순서대로 $`3\times3`$에 배치한다. | $`H_n`$ |
| ⑦ | $`H\sim T_F^{-1}H_nT_M`$으로 원래 좌표로 돌아간다. | 원래 좌표의 $`H`$ |

이렇게 구한 $`H`$를 6장에서는 회전·이동 복원에 사용한다. 7.4에서는 대응점의 출발·도착 좌표를 **검출된 사각형 → 펼친 정사각형**으로 정해 같은 호모그래피 추정 원리를 사용한다.

---

## 6. 호모그래피에서 Rotation(회전)과 Translation(이동) 구하기

### 6.1 $`K`$를 제거하고 전체 배율을 맞춘다

![호모그래피에서 회전과 이동 복원](16_aruco_assets/slide_14.png)

여기서는 $`H`$의 **세 열**을 $`\mathbf h_1,\mathbf h_2,\mathbf h_3`$라고 쓴다.

4장의 굵은 $`\mathbf h`$는 9개 숫자를 나열한 벡터였다. 이 장의 $`\mathbf h_1`$은 $`H`$의 첫 열 숫자 3개이다. 예를 들어 $`H=\begin{bmatrix}a&b&c\\d&e&f\\g&h&j\end{bmatrix}`$이면:

```math
\mathbf h_1=\begin{bmatrix}a\\d\\g\end{bmatrix},\quad
\mathbf h_2=\begin{bmatrix}b\\e\\h\end{bmatrix},\quad
\mathbf h_3=\begin{bmatrix}c\\f\\j\end{bmatrix}.
```

```math
H=\begin{bmatrix}\mathbf h_1&\mathbf h_2&\mathbf h_3\end{bmatrix}
=\lambda K\begin{bmatrix}\mathbf r_1&\mathbf r_2&t\end{bmatrix}
```

양변에 $`K^{-1}`$을 곱하면:

```math
K^{-1}\mathbf h_1=\lambda\mathbf r_1,\qquad
K^{-1}\mathbf h_2=\lambda\mathbf r_2,\qquad
K^{-1}\mathbf h_3=\lambda t
```

회전 행렬의 열은 길이가 1이다. 따라서:

$`K^{-1}`$은 카메라 내부 변환을 되돌리므로, $`K^{-1}K=I`$를 이용하면 첫 열에서 다음처럼 $`K`$가 없어진다.

```math
K^{-1}\mathbf h_1
=K^{-1}(\lambda K\mathbf r_1)
=\lambda(K^{-1}K)\mathbf r_1
=\lambda\mathbf r_1.
```

이 벡터는 길이 1인 회전축을 $`\lambda`$배 한 것이다. 벡터의 길이 $`\|(x,y,z)^T\|=\sqrt{x^2+y^2+z^2}`$를 구하면 배율의 크기를 알아낼 수 있다.

```math
\|K^{-1}\mathbf h_1\|=|\lambda|\|\mathbf r_1\|=|\lambda|
```

$`H`$의 전체 부호를 마커가 카메라 앞에 놓이도록 선택하면, 배율의 크기를 다음과 같이 구한다.

```math
\boxed{\lambda=\|K^{-1}\mathbf h_1\|\quad\text{또는}\quad\|K^{-1}\mathbf h_2\|}
```

```math
\boxed{\mathbf r_1=\frac{K^{-1}\mathbf h_1}{\lambda},\quad
\mathbf r_2=\frac{K^{-1}\mathbf h_2}{\lambda},\quad
t=\frac{K^{-1}\mathbf h_3}{\lambda}}
```

여기서 $`\lambda`$는 **벡터의 길이인 노름 자체**이다. $`K^{-1}\mathbf h_1`$에서 이 배율을 제거하려면 **$`\lambda`$로 나눈다**. 물리적으로 마커가 카메라 앞쪽에 놓이는 부호를 선택해야 한다.

### 6.2 세 번째 회전축은 외적으로 구한다

```math
\boxed{\mathbf r_3=\mathbf r_1\times\mathbf r_2},\qquad
\boxed{R=\begin{bmatrix}\mathbf r_1&\mathbf r_2&\mathbf r_3\end{bmatrix}}
```

외적은 앞 두 축에 수직인 세 번째 축을 만든다. 일반적으로 $`a\times b`$는:

```math
\begin{bmatrix}a_1\\a_2\\a_3\end{bmatrix}\times
\begin{bmatrix}b_1\\b_2\\b_3\end{bmatrix}
=\begin{bmatrix}a_2b_3-a_3b_2\\a_3b_1-a_1b_3\\a_1b_2-a_2b_1\end{bmatrix}
```

### 6.3 중요한 복원 계산 예시

**보충 계산 예시:**

```math
K=\begin{bmatrix}800&0&320\\0&800&240\\0&0&1\end{bmatrix},\qquad
H=\begin{bmatrix}1600&0&3520\\0&1600&4640\\0&0&6\end{bmatrix}
```

**① $`K`$의 효과를 되돌린다.**

이 예시에서 $`K^{-1}`$은 왜 저 모양일까? 임의의 벡터에 $`K`$를 곱한 결과를 $`\mathbf w=(w_1,w_2,w_3)^T`$라고 하자.

```math
\begin{bmatrix}w_1\\w_2\\w_3\end{bmatrix}
=K\begin{bmatrix}X\\Y\\Z\end{bmatrix}
=\begin{bmatrix}800X+320Z\\800Y+240Z\\Z\end{bmatrix}.
```

세 번째 줄에서 $`Z=w_3`$, 첫째 줄에서 $`X=(w_1-320w_3)/800`$, 둘째 줄에서 $`Y=(w_2-240w_3)/800`$이다. 이 세 식의 계수를 행렬에 놓으면 아래 $`K^{-1}`$이 된다.

```math
K^{-1}=\begin{bmatrix}1/800&0&-320/800\\0&1/800&-240/800\\0&0&1\end{bmatrix}
```

첫 번째와 두 번째 열에 곱하면:

```math
K^{-1}\mathbf h_1
=K^{-1}\begin{bmatrix}1600\\0\\0\end{bmatrix}
=\begin{bmatrix}1600/800\\0\\0\end{bmatrix}
=\begin{bmatrix}2\\0\\0\end{bmatrix}
```

```math
K^{-1}\mathbf h_2
=K^{-1}\begin{bmatrix}0\\1600\\0\end{bmatrix}
=\begin{bmatrix}0\\2\\0\end{bmatrix}
```

세 번째 열은:

```math
K^{-1}\mathbf h_3
=\begin{bmatrix}(3520-320\cdot6)/800\\(4640-240\cdot6)/800\\6\end{bmatrix}
=\begin{bmatrix}(3520-1920)/800\\(4640-1440)/800\\6\end{bmatrix}
=\begin{bmatrix}2\\4\\6\end{bmatrix}
```

**② 노름으로 배율을 구한다.**

```math
\lambda=\sqrt{2^2+0^2+0^2}=\boxed{2}
```

**③ 앞 두 회전축과 이동을 나눈다.**

```math
\mathbf r_1=\frac12\begin{bmatrix}2\\0\\0\end{bmatrix}=\begin{bmatrix}1\\0\\0\end{bmatrix},\qquad
\mathbf r_2=\frac12\begin{bmatrix}0\\2\\0\end{bmatrix}=\begin{bmatrix}0\\1\\0\end{bmatrix}
```

```math
t=\frac12\begin{bmatrix}2\\4\\6\end{bmatrix}
=\boxed{\begin{bmatrix}1\\2\\3\end{bmatrix}}
```

**④ 외적으로 세 번째 축을 구한다.**

```math
\mathbf r_3=\begin{bmatrix}0(0)-0(1)\\0(0)-1(0)\\1(1)-0(0)\end{bmatrix}
=\begin{bmatrix}0\\0\\1\end{bmatrix}
```

```math
\boxed{R=I,\qquad t=(1,2,3)^T}
```

$`R=I`$는 이 예시의 마커 축과 카메라 축의 방향이 같다는 뜻이다. $`t`$는 **마커 원점의 카메라 좌표**이며, 카메라 자체의 마커 기준 위치와 구분한다.

---

## 7. Detection(검출) 과정 자세히 보기

### 7.1 Adaptive thresholding(적응형 임계처리)

![지역 임계값과 여러 창 크기](16_aruco_assets/slide_18.png)

**그림 읽기:** 위쪽은 조명과 배경이 있는 원영상, 아래쪽은 지역마다 임계값을 적용한 결과이다. 영상 전체에 한 임계값을 쓰는 대신, 각 픽셀 주변의 밝기로 임계값을 정한다.

각 픽셀 주변에서 살펴볼 정사각형 창의 한 변 크기를 $`s_w`$, 그 창 안 픽셀 밝기의 합을 $`S_N`$이라고 하자. 창 안의 픽셀 수는 $`s_w^2`$이므로 주변 평균 밝기는 $`S_N/s_w^2`$이다.

| 방법 | 임계값 공식 | 의미 |
|---|---|---|
| Spatial threshold(비율을 이용한 지역 임계값) | $`T=\dfrac{S_N}{s_w^2}\dfrac{100-p}{100}`$ | 주변 평균보다 $`p\%`$ 낮게 |
| Adaptive mean threshold(평균 기반 적응형 임계값) | $`T=\dfrac{S_N}{s_w^2}-c`$ | 주변 평균에서 상수 $`c`$ 빼기 |
| Adaptive Gaussian threshold(가우시안 기반 적응형 임계값) | $`T=\mu_G-c`$ | 가까운 픽셀에 큰 가중치를 준 평균에서 $`c`$ 빼기 |

**보충 계산 예시:** $`3\times3`$ 창의 밝기 합이 $`900`$, $`p=15`$, $`c=10`$이면:

```math
\mu=\frac{900}{3\times3}=100
```

```math
T_{\mathrm{spatial}}=100\frac{100-15}{100}=100(0.85)=\boxed{85}
```

```math
T_{\mathrm{mean}}=100-10=\boxed{90}
```

검정 영역을 찾는 표현이라면 밝기가 임계값보다 낮은 픽셀을 검정 쪽으로 분류한다. 출력 0·1의 부호는 이진화 방식에 맞춰 구분한다.

가우시안 가중 평균도 실제로는 **가중치의 합으로 정규화한 평균**이다.

일반적인 가중 평균은 $`\mu_G=(\sum_\ell w_\ell I_\ell)/(\sum_\ell w_\ell)`$이다. $`I_\ell`$은 이웃 밝기, $`w_\ell`$은 그 밝기에 줄 가중치이다. **밝기마다 가중치를 곱해 더한 뒤, 가중치 합으로 나눈다.** 정규화한 가중치의 합이 이미 1이면 분모를 따로 적지 않아도 된다. 예를 들어 $`3\times3`$ 가중치가 $`\frac1{16}\begin{bmatrix}1&2&1\\2&4&2\\1&2&1\end{bmatrix}`$이고 중심 밝기만 180, 나머지 8칸이 80이면:

```math
\mu_G=\frac{4(180)+(16-4)(80)}{16}
=\frac{720+960}{16}=105
```

```math
T_G=105-10=\boxed{95}
```

창 크기를 $`3\times3`$, $`13\times13`$, $`23\times23`$처럼 바꾸어 임계처리를 반복하면, 서로 다른 주변 범위의 밝기를 기준으로 후보를 찾을 수 있다. 창의 $`3\times3`$은 **마커 데이터가 $`3\times3`$이라는 뜻이 아니다.**

### 7.2 Boundary extraction(경계 추출): 그림 순서대로

아래 그림은 검정 영역의 경계를 한 픽셀씩 따라가는 과정이다. **회색으로 표시된 칸은 검정 픽셀**, 빨간색은 선택하거나 따라간 경계 픽셀을 뜻한다.

| ① 처음 만난 검정 칸 | ② 이웃 칸으로 이동 |
|---|---|
| ![시작 경계점](16_aruco_assets/boundary_start.png) | ![다음 경계점 탐색](16_aruco_assets/boundary_next.png) |
| 왼쪽 위부터 Raster scan(줄 단위 순차 탐색)을 하다가 물체를 처음 만난다. | 현재 점 주변을 정해 둔 순서로 살펴 다음 경계점을 정한다. |

| ③ 같은 물체의 윤곽 따라가기 | ④ 다음 물체 탐색 |
|---|---|
| ![누적 경계 추적](16_aruco_assets/boundary_trace.png) | ![다음 물체 탐색](16_aruco_assets/boundary_new.png) |
| 물체 내부로 들어가지 않고 배경과 맞닿는 부분을 이어간다. | 경계 추적을 마친 뒤 순차 탐색을 이어서 다른 영역도 찾는다. |

![8방향 이웃 탐색 순서](16_aruco_assets/neighbor_order.png)

그림의 8-neighborhood(8방향 이웃)는 오른쪽부터 오른쪽 아래, 아래, 왼쪽 아래, 왼쪽, 왼쪽 위, 위, 오른쪽 위 순으로 번호가 붙어 있다. **검정 칸 중 배경과 이웃한 칸이 경계가 될 수 있다.** 실제 추적에서는 현재 진행 방향과 이웃 탐색을 시작하는 위치도 고려한다. 그림의 번호는 이웃 방향을 구분한 것으로, 매번 무조건 오른쪽부터 아무 검정 칸이나 고르라는 뜻은 아니다.

### 7.3 Rectangle candidates(사각형 후보)

![윤곽을 다각형으로 근사하고 볼록한 후보 선택](16_aruco_assets/slide_29.png)

1. **Polygonal approximation(다각형 근사):** 많은 윤곽점을 몇 개의 꼭짓점과 선분으로 단순화한다.
2. 네 꼭짓점의 **Convex quadrilateral(볼록 사각형)** 후보를 고른다.

**그림 읽기:** 주황 점은 안쪽으로 꺾인 Non-convex vertex(오목한 꼭짓점), 초록 점들은 바깥 윤곽을 이루는 볼록한 꼭짓점이다. 점선은 오목한 점을 포함한 원래 윤곽과 후보 외곽의 차이를 보여 준다.

비스듬히 찍힌 정사각형은 영상에서 직각이 아닐 수 있으므로, 영상에서부터 완벽한 직사각형만 찾는 것은 아니다. **사각형 후보를 찾은 뒤 호모그래피로 편다.**

### 7.4 Squaring(정사각형으로 펴기)

![사각형 보정 전후](16_aruco_assets/squaring.png)

**왼쪽:** 비스듬한 마커와 네 꼭짓점. **오른쪽:** 정면에서 본 표준 정사각형 모습. 이 변환이 Perspective warping(원근 변환으로 펴기)이다.

원래 마커 평면 좌표와 영상 좌표를 연결하는 $`H`$를 알고 있다면, 펼친 정사각형의 각 위치에 넣을 밝기를 원래 사진의 어디에서 가져올지 계산할 수 있다. 이를 식으로 쓰면 다음과 같다.

```math
\eta\begin{bmatrix}u\\v\\1\end{bmatrix}
=H\begin{bmatrix}x_w\\y_w\\1\end{bmatrix}
=H\Omega\begin{bmatrix}x_s\\y_s\\1\end{bmatrix}
```

$`\Omega`$는 **펼친 출력 영상의 좌표를 실제 마커 평면 좌표로 바꾸는 스케일·원점 관계**이다. 평면의 좌표 크기와 원점을 변환하는 행렬을 $`\Omega`$로 정의한다. 동차좌표의 모든 성분에 같은 수를 곱하는 것은 좌표의 실제 확대·축소와 다르다.

이 식은 **출력 영상에서 채우려는 위치 $`(x_s,y_s)`$를 정한 뒤, 원래 사진의 어디에서 밝기를 가져올지 찾는 계산**이다. $`\Omega`$가 출력 좌표를 실제 마커 좌표 $`(x_w,y_w)`$로 바꾸고, $`H`$가 그 마커 좌표를 원영상의 $`(u,v)`$로 보낸다. 마지막에는 앞과 똑같이 동차좌표의 세 번째 성분으로 나눈다.

예를 들어 왼쪽 위가 원점이고 한 변 $`L`$인 마커를 출력의 연속 좌표 $`0\le x_s,y_s\le W`$에 대응시키면:

```math
\Omega=\begin{bmatrix}L/W&0&0\\0&L/W&0\\0&0&1\end{bmatrix}
```

출력 한 변에 마커 전체 칸이 $`m+2b`$개 있고, 칸당 한 변을 $`q`$픽셀로 잡으면:

```math
\boxed{W=q(m+2b)}
```

**보충 계산 예시:** 데이터 $`6\times6`$, 테두리 $`b=1`$, 한 칸의 한 변을 $`q=4`$픽셀로 정하면:

```math
W=4(6+2)=\boxed{32\text{ pixels}}
```

이 예시에서는 **비트 한 칸의 한 변이 4픽셀**이므로, 한 칸의 전체 픽셀 수는 $`4\times4=16`$이다. 칸의 한 변 픽셀 수 $`q`$와 전체 픽셀 수 $`q^2`$를 구분한다.

### 7.5 Bits extraction(비트 추출): 각 칸을 0·1로 읽기

![흑백 칸과 비트 판정 그림](16_aruco_assets/bit_reading.png)

1. 펴진 마커에 <strong>Otsu thresholding(오쓰 임계처리)</strong>을 적용해 검정·흰 픽셀로 나눈다.
2. 칸 경계의 흐림이나 섞임을 줄이기 위해 **각 비트 칸 안의 가장자리 픽셀**을 제외한다.
3. 남은 픽셀 중 흰색이 절반보다 많으면 비트를 1, 그렇지 않으면 0으로 읽는다.

```math
\boxed{b_{ij}=\begin{cases}1,&N_{\mathrm{white}}>N_{\mathrm{valid}}/2\\0,&\text{그 외}\end{cases}}
```

**보충 계산 예시:** 한 비트 칸이 $`4\times4`$픽셀이고 가장자리 한 줄씩을 제외한다면:

```math
N_{\mathrm{valid}}=(4-2)\times(4-2)=4
```

```math
N_{\mathrm{white}}=3\Rightarrow3>4/2=2\Rightarrow b=1
```

```math
N_{\mathrm{white}}=2\Rightarrow2\not>2\Rightarrow b=0
```

여기서 제외하는 것은 **비트 칸 내부의 가장자리 픽셀**이다. 마커 전체의 검정 테두리를 아예 확인하지 않는다는 뜻이 아니다. 데이터와 테두리의 역할을 구분한다.

---

## 8. Recognition(인식)과 Refinement(미세 조정)

### 8.1 비트 패턴을 사전과 비교한다

추출한 비트 배열을 사전의 패턴과 비교한다. 마커가 회전해 찍힐 수 있으므로 회전 방향도 확인해야 한다. 단순히 현재 사진의 왼쪽 위를 무조건 모델의 ①로 정하지 않는다.

검출은 **네 꼭짓점의 영상 위치**, 인식은 **ID와 코너의 올바른 대응 순서**를 제공한다. 작은 비트 오류는 사전의 해밍 거리와 허용 오차 조건 안에서 정정할 수 있다.

### 8.2 Reprojection error(재투영 오차) 줄이기

![재투영 오차의 비선형 최적화](16_aruco_assets/slide_15.png)

DLT로 얻은 $`H`$나 자세는 초기 추정이다. 이를 이용해 **모델 점을 다시 영상에 찍어 본 좌표**와 실제 검출한 좌표의 차이를 줄인다.

```math
\boxed{E=\sum_{i=1}^{N}\sum_{k=1}^{K_i}
\|\mathbf f_{ik}-\hat{\mathbf u}_{ik}\|^2}
```

- $`i`$: 사용한 영상·관측 묶음 번호
- $`k`$: 그 관측 안의 대응점 번호
- $`\mathbf f_{ik}`$: 실제 검출한 영상점
- $`\hat{\mathbf u}_{ik}`$: 현재 모델로 예측한 재투영점. 왜곡 좌표와 비교한다면 예측에도 같은 왜곡 모델을 반영한다.

점 하나의 차이가 $`(\Delta u,\Delta v)`$이면 제곱 거리는 $`\Delta u^2+\Delta v^2`$이다.

$`\sum`$가 두 번 나오는 것은 **한 영상 안의 모든 점을 더하고, 그것을 모든 영상에 대해 다시 더하기** 때문이다. 영상 한 장에 점이 네 개라면 식은 단순히 $`E=E_1+E_2+E_3+E_4`$이다. 여기서:

```math
E_k=(u_k^{\mathrm{det}}-u_k^{\mathrm{pred}})^2
+(v_k^{\mathrm{det}}-v_k^{\mathrm{pred}})^2.
```

det는 Detected(검출한 값), pred는 Predicted(예측한 값)를 뜻한다. 제곱하므로 왼쪽으로 틀린 오차와 오른쪽으로 틀린 오차가 더할 때 상쇄되지 않는다. 계산한 $`E`$가 작아지도록 회전·이동 등의 추정값을 조정한다.

**보충 계산 예시:** 검출점 $`(101,80)`$, 재투영점 $`(100,82)`$이면:

```math
E_1=(101-100)^2+(80-82)^2=1^2+(-2)^2=\boxed{5}
```

다른 점의 제곱 오차가 2이면 전체 합은 $`5+2=7`$이다. 위 식은 모든 점의 **제곱 오차를 더한 값**이므로, 별도 평균을 내라는 조건이 없으면 점 개수로 나누지 않는다.

Fine-tuning(미세 조정)의 코너 정밀화와, 재투영 오차를 줄이는 모델 파라미터 최적화는 관련되지만 같은 연산이라고 단정하지 않는다.

---

## 9. 퀴즈 직전 총정리

### 9.1 공식만 빠르게 보기

**데이터·테두리 칸 수**

```math
\text{데이터 bits}=m^2,\qquad \text{전체 한 변 칸 수}=m+2b
```

**비트 오류 정정**

```math
t_{\max}=\left\lfloor\frac{d_{\min}-1}{2}\right\rfloor
```

**평면 마커 투영**

```math
\eta(u,v,1)^T=H(x,y,1)^T,\qquad H\sim K[\mathbf r_1\ \mathbf r_2\ t]
```

**호모그래피 추정**

```math
A\mathbf h\approx\mathbf0,\quad\|\mathbf h\|=1,\quad
A=U\Sigma V^T\Rightarrow\mathbf h=V\text{의 마지막 열}
```

**좌표 정규화와 복원**

```math
s_n=\frac{\sqrt2}{\bar d},\qquad
T=\begin{bmatrix}s_n&0&-s_n\bar x\\0&s_n&-s_n\bar y\\0&0&1\end{bmatrix},\qquad
H\sim T_F^{-1}H_nT_M
```

**자세 복원**

```math
\lambda=\|K^{-1}\mathbf h_1\|,\quad
\mathbf r_1=K^{-1}\mathbf h_1/\lambda,\quad
\mathbf r_2=K^{-1}\mathbf h_2/\lambda
```

```math
\mathbf r_3=\mathbf r_1\times\mathbf r_2,\qquad
t=K^{-1}\mathbf h_3/\lambda
```

> [!IMPORTANT]
> **헷갈리지 않기**\
> **ID를 알아내는 것**과 **위치·방향을 구하는 것**은 다르다.
> <strong>모델 좌표 $`(x,y,0)`$</strong>와 <strong>영상 픽셀 $`(u,v)`$</strong>를 대응시킨다.\
> **$`H`$의 평면식에는 3개 성분**, 일반 투영식의 3차원 점에는 4개 성분의 동차좌표를 쓴다.\
> **동차좌표는 마지막 성분으로 나누기. 정규화는 평균을 빼고 평균 거리를 $`\sqrt2`$로 맞추기.**

---
