# probability_statistics

확률과 통계 수업 시간에 Jupyter Notebook으로 푼 실습 노트북을 모아 둔 저장소입니다. 여러 확률분포의 pdf와 cdf 그리기, 난수 시뮬레이션, 가설검정, 최대가능도 추정과 베이즈 추정을 numpy, scipy, pandas, matplotlib, seaborn으로 직접 계산해 봅니다.

노트북에 실행 결과가 저장되어 있어서 GitHub에서 바로 출력과 그래프를 볼 수 있습니다.

## 노트북 구성

| 파일 | 주제 | 내용 |
| --- | --- | --- |
| `Binomial_test.ipynb` | 이항검정과 가설검정 | 이항검정, 카이제곱 적합도와 독립성 검정, z검정, t검정, 등분산 검정(Bartlett, Fligner, Levene), KS 검정, 샤피로윌크 정규성 검정 |
| `Categorical_random_variable.ipynb` | 카테고리분포와 다항분포 | 다항분포의 pmf와 난수 생성, 이항분포 시뮬레이션과 이론값 비교, iris 데이터 countplot, violinplot, boxplot |
| `Distribution_function.ipynb` | 확률분포 그리기 | 지수분포, 베타분포, 감마분포, 디리클레분포의 pdf와 cdf, 베타분포 확률 계산, 최빈값 |
| `Estimation_and_test(1).ipynb` | 모수 추정 | 베타분포 모수 추정, 최대가능도 추정, 정규분포 likelihood 시각화, 보스턴 주택 데이터의 RM과 LSTAT 분포 |
| `Estimation_and_test(2).ipynb` | 베이즈 추정 | 베르누이분포 모수의 베타 사전분포 갱신, 정규분포 기댓값과 분산 추정 |
| `Importing_files.ipynb` | CSV 불러오기와 기초통계량 | students.csv에서 평균, 중앙값, 최빈값, 백분위수, 분산, 표준편차, boxplot, IQR 기반 이상치 검출 |
| `Significance_Probability.ipynb` | 유의확률과 기각역 | 귀무가설과 p-value 시각화, 이항분포 검정통계량의 pmf와 cdf, 정규분포와 t분포에서 p-value 계산 |
| `Student's t-distribution.ipynb` | t분포, 카이제곱분포, F분포 | FRED 주가지수 데이터로 로그수익률과 Q-Q plot, t분포 pdf, t통계량 분포, 카이제곱분포와 F분포 시뮬레이션, t^2과 F분포의 관계 |
| `normal_distribution.ipynb` | 정규분포 | 정규분포 pdf, 난수와 정규분포 적합, iris 데이터, NASDAQ 일간 수익률, Q-Q plot, 중심극한정리 시뮬레이션, 확률 계산 |
| `scipy.ipynb` | scipy.stats 기초 | 정규분포, 균등분포, 베르누이분포, 이항분포의 pmf와 pdf, 난수 생성, quad로 기댓값과 분산 계산, describe |

## 실행 방법

Python 3 기준입니다. 필요한 패키지는 `requirements.txt`에 적어 두었습니다.

```bash
pip install -r requirements.txt
jupyter notebook
```

Jupyter가 따로 없다면 `pip install notebook`을 먼저 실행하거나 VS Code에서 노트북 파일을 열어도 됩니다.

## 데이터와 실행 메모

- `Importing_files.ipynb`, `Significance_Probability.ipynb`, `normal_distribution.ipynb`는 `students.csv`를 읽습니다. 이 파일은 저장소에 없고, 노트북에도 `C:\Users\Hoseo\...` 같은 로컬 경로가 그대로 적혀 있어서 실행하려면 경로를 본인 환경에 맞게 고쳐야 합니다. `Importing_files.ipynb`와 `normal_distribution.ipynb`는 5번 열(`math score`), `Significance_Probability.ipynb`는 6번 열(`weight`)을 씁니다.
- `Student's t-distribution.ipynb`와 `normal_distribution.ipynb`는 `pandas_datareader`로 FRED에서 SP500, NASDAQCOM, DJCA, NIKKEI225 데이터를 가져옵니다. 인터넷 연결이 필요합니다.
- 노트북을 만들 때보다 지금 라이브러리 버전이 올라가서 그대로 돌지 않는 셀이 있습니다.
  - `scipy.stats.binom_test`는 SciPy 1.12에서 `scipy.stats.binomtest`로 바뀌며 제거됐습니다.
  - `sns.distplot`은 seaborn 0.13에서 deprecated 상태이고 seaborn 0.14에서 제거될 예정입니다. 지금은 `sns.histplot`이나 `sns.displot`을 쓰면 됩니다.
  - `sklearn.datasets.load_boston`은 scikit-learn 1.2에서 제거됐습니다.
- 실습하면서 적은 메모가 코드 셀에 들어가 있어서 문법 오류가 나는 셀이 몇 개 있습니다. 수업 기록을 그대로 남겨 두었습니다.

## English

Practice notebooks from a probability and statistics course, written in Jupyter Notebook. They cover distribution functions (exponential, beta, gamma, Dirichlet, normal, t, chi-square, F), random sampling simulations, categorical and multinomial distributions, point estimation by the method of moments and maximum likelihood, Bayesian updating, hypothesis testing (z-test, t-test, chi-square, binomial test, KS test, Shapiro-Wilk, variance tests), and basic summary statistics with pandas. Outputs and plots are saved in the notebooks, so they can be viewed on GitHub. Requires Python 3 and the packages listed in `requirements.txt`. A few notebooks read a local `students.csv` file or download data from FRED with `pandas_datareader`, and some cells use APIs that have been deprecated or removed in newer versions of scipy, seaborn, and scikit-learn.

## 日本語

確率統計の授業で作った Jupyter Notebook の練習ノートをまとめたリポジトリです。各種確率分布の確率密度関数と累積分布関数、乱数シミュレーション、多項分布とカテゴリ分布、最尤推定とベイズ推定、仮説検定（t検定、二項検定、カイ二乗検定、KS検定、正規性の検定など）、pandas での基本統計量を扱っています。図や実行結果はノートブックに保存済みなので GitHub 上で確認できます。実行には Python 3 と `requirements.txt` のパッケージが必要です。一部のノートブックはローカルの `students.csv` を参照したり、`pandas_datareader` で FRED からデータを取得したりします。古いライブラリ向けの API を使っているセルも一部あります。
