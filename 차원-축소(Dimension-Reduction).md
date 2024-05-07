### Dimension Reduction (차원 축소)
- 우리가 다루는 데이터들은 보통 3차원 공간에서는 표현하기 힘든 고차원의 데이터인 경우가 많다.
- 차원이 커질 수록 데이터 간 거리가 크게 늘어나며, 데이터가 희소화된다.
- 고차원을 이루는 feature 중 상대적으로 중요도가 떨어지는 feature가 존재할 수 있기 때문에  
  계산 비용이 많이 들고 분석에 필요한 시각화가 어렵다.
- 머신러닝에서는 고차원 데이터를 다루는 경우가 많으며, 희소 데이터를 학습 시 예측 성능이 좋지 않다.
- 차원 축소를 통해 Spares Data를 Dense하게 만들 필요가 있다.
- feature가 많을 경우 독립변수 간 상관관계가 높아질 가능성이 높고, 이로 인해 다중 공선성문제가 발생할 수 있다.
- 차원 축소로 인해 표현력이 일부 손실되지만, 손실을 감수하더라도 계산 효율을 얻기 위해 사용한다.

---
#### PCA (Principal Component Analysis), 주성분 분석
- 고차원의 데이터를 저차원으로 압축하는 대표적인 차원 축소방법이다.
- 데이터의 특성을 눈으로 쉽게 파악할 수 있도록 하며, 연산 속도에 큰 이점을 얻을 수 있다.
- 고차원 데이터를 저차원 데이터로 압축하기 위해서는 먼저, 데이터를 가장 잘 표현하는 축을 설정해야 한다.
- 2차원 공간에서 1차원 공간으로 차원 축소를 진행하면, 1차원 공간 상에서 데이터 분포가 가장 넓게 퍼지게 만드는 고유벡터를 찾아야한다.
- 고유 벡터를 찾았다면 feature 데이터들을 고유 벡터 축에 투영시킴으로써 주성분을 찾아낼 수 있게 된다.

<div style="display: flex;">
    <div style="flex: 1;">
        <img src="https://github.com/SOYOUNGdev/study-machine_learning/assets/115638411/e41dd767-24b1-42c4-b887-17c6f50db715" width="900" style="margin-left: -500px;">
    </div>
    <div style="flex: 1;">
        <img src="https://github.com/SOYOUNGdev/study-machine_learning/assets/115638411/a9297bad-0fc6-4bee-8524-3290b8e52fcd" width="500" style="margin-top:50px; margin-left: 100px;">
    </div>
</div>


#### LDA (Linear Discriminant Analysis)
- PCA와 유사하지만, 분류에서 사용하기 쉽도록 개별 클래스를 분별할 수 있는 기준을 최대한 유지하면서 차원을 축소한다.
- PCA는 가장 큰 분산을 가지는 축을 찾았지만, LDA는 입력 데이터의 클래스를 최대한 분리할 수 있는 축을 찾는다.
- 클래스를 최대한 분리하기 위해서 클래스 간 분산을 최대화하고 클래스 내부 분산을 최소화 하는 방식으로 차원을 축소한다.

<div style="display: flex">
    <div>
        <img src="https://github.com/SOYOUNGdev/study-machine_learning/assets/115638411/7493ba04-26ec-4374-b215-b30a2625c6b7" width="650" style="margin:20px; margin-left: -20px">
    </div>
    <div>
        <img src="https://github.com/SOYOUNGdev/study-machine_learning/assets/115638411/9a490a68-f524-48e3-a5f6-55ee3f79bb53" width="650" style="margin:20px; margin-left: 0">
    </div>
</div>