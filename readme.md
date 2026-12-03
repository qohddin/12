# 학급별 영어 성적 분포 비교 시각화 웹 애플리케이션

평균이 같더라도 데이터의 분포가 다를 수 있다는 통계적 개념을 시각적으로 학습하고 비교할 수 있는 단일 파일 기반 웹 애플리케이션입니다. 비전공자 및 기초 통계 학습자를 위해 작성되었습니다.

---

## 📌 프로젝트 개요

* **목적**: 평균(Mean)에만 의존한 데이터 해석의 한계를 이해하고, **표준편차, 사분위수(IQR), 히스토그램, 상자 그림(Box Plot)**을 통해 데이터 분포의 차이를 다각도로 분석합니다.
* **특징**: 
  * 외부 라이브러리(Chart.js, D3 등) 없이 순수 **HTML/CSS/JavaScript 및 SVG**로 구현되었습니다.
  * 단일 파일(`index.html`) 구성으로 별도의 서버 또는 빌드 과정 없이 바로 실행할 수 있습니다.

---

## ✨ 주요 기능

1. **데이터 입력 및 유효성 검사**
   * 쉼표(`,`)로 구분된 성적 데이터를 자유롭게 입력 및 수정할 수 있습니다.
   * 문자 입력, 빈 값, 데이터 개수 부족 등의 오류를 화면 내 알림 메시지로 표시합니다 (`alert` 사용 금지 조건 반영).

2. **기술 통계량 및 5수 요약 표 (Five-Number Summary)**
   * **기본 통계량**: 평균(Mean), 중앙값(Median), 최빈값(Mode), 표본 표준편차(Sample Standard Deviation)
   * **5수 요약**: 최솟값(Min), 제1사분위수($Q_1$), 중앙값($Q_2$), 제3사분위수($Q_3$), 최댓값(Max)

3. **데이터 시각화 (SVG 기반)**
   * **히스토그램 (Histogram)**: 10점 구간 단위(0-10, 10-20, ..., 90-100)로 학급별 점수 분포를 나란히 비교합니다.
   * **상자 그림 (Box Plot)**:
     * $Q_1$, $Q_2$, $Q_3$ 영역을 상자로 표현합니다.
     * $1.5 \times \text{IQR}$ 범위를 벗어나는 데이터는 **이상치(Outlier)**로 별도 표시합니다.

4. **자동 해석 문장 생성**
   * 입력된 통계 수치를 바탕으로 학급 간 성적 분포 차이 및 이상치 여부를 3~4줄의 문장으로 자동 요약/해석합니다.

---

## 📐 통계 계산 방식

이 프로젝트는 수학적/통계적 정확성을 위해 아래 알고리즘을 사용합니다.

1. **표본 표준편차 ($s$)**
   $$s = \sqrt{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2}$$
   * 모표준편차($n$)가 아닌 표본 표준편차($n-1$) 공식을 적용합니다.

2. **사분위수 선형 보간법 (Linear Interpolation)**
   * 위치 계산: $p = (n - 1) \times q$
   * 정수 부분 $k = \lfloor p \rfloor$, 소수 부분 $r = p - k$ 일 때,
   * 사분위수 $Q(q) = x_k + r \times (x_{k+1} - x_k)$ 로 산출합니다.

3. **이상치 판정 (IQR Fence)**
   * $\text{IQR} = Q_3 - Q_1$
   * Lower Fence: $Q_1 - 1.5 \times \text{IQR}$
   * Upper Fence: $Q_3 + 1.5 \times \text{IQR}$
   * Fence 범위를 벗어난 값을 이상치(Outlier)로 간주하며, 수염(Whisker)의 끝은 이상치를 제외한 최솟값과 최댓값에 연결됩니다.

---

## 🚀 실행 방법

### 방법 1. 웹 브라우저에서 직접 실행
1. 리포지토리의 `index.html` 파일을 다운로드합니다.
2. `index.html` 파일을 더블 클릭하여 Chrome, Edge, Safari 등 웹 브라우저에서 실행합니다.

### 방법 2. VS Code Live Server 이용
1. VS Code에서 `index.html` 파일을 엽니다.
2. 우측 하단의 **Go Live** 버튼을 누르거나, 파일 우클릭 후 **Open with Live Server**를 선택합니다.

---

## 🛠️ 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Markup & Styling** | HTML5, CSS3 (CSS Variables, Flexbox, Grid) |
| **Logic** | Vanilla JavaScript (ES6+) |
| **Graphics** | Dynamic SVG Element Generation (`document.createElementNS`) |

---

## 📂 파일 구조

```
.
├── index.html     # HTML, CSS, JavaScript가 통합된 단일 애플리케이션 파일
└── README.md      # 프로젝트 안내 문서
```