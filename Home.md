Welcome to the 2DOVR wiki!


## 2次元最適速度(Optimal velocity) モデル
OVモデルとは，交通流におけるクルマの運動を微分方程式で表したモデルです．
ひとことで言うと，加速度を自己の速度と最適速度の差から決めるというモデルです．

当初1次元交通流において提唱され研究が進みました．
高速道路における交通流をイメージすればわかりやすいと思います．
交通のボトルネックが存在しなくても，クルマの密度が増えると渋滞が発生することが理論的に
解明されました．一般に自然渋滞と呼ばれている現象です．

その後，2次元OVモデルが提唱され，シミュレーションなどを用いて解析が進められました．
実際のクルマの交通の場合，道路ネットワーク上の交通流ですが，このモデルでは道路ネットワーク
を仮定していません．むしろ鳥の群れや魚群のなどの群行動をイメージしたほうがわかりやすいかもしれません．

2次元OVモデルを具体的に示します．
j番目のロボット（粒子）の位置を $\vec{x}_j(t)$
と表すと，
2次元OVモデルは下記の運動方程式で記述されます．

<img src="https://latex.codecogs.com/gif.latex?\ddot{\vec{x}}_j(t)=a\left\{\sum_k&space;\vec{V}(\vec{r}_{kj},\dot{\vec{x}}_j)-\dot{\vec{x}}_j(t)&space;\right\}" />  

```math
\ddot{\vec{x}}_j(t) = a \left\{ \sum_k \vec{V}(\vec{r}_{kj} , \dot{\vec{x}}_j)-\dot{\vec{x}}_j(t) \right\}  
```

aを感応度とよびます．
感応度が正である場合，自己の速度を目標値，つまり最適速度Vに近づけるように加速度を調節するモデルと言えます．

## 最適速度関数
では，最適速度とはどういうものでしょうか？
現実をイメージすると，車間距離が短い場合には速度を落とし，車間距離が大きくなってくると，速度を上げると
思います．
しかし最高速度には限界があるので，無制限に速度を上げるというのは現実的ではありません．
つまり，OV関数はシグモイド関数のような形を想定します．

原理的にはどの様な関数を与えてもよいのですが，
具体的にVは次式で与えられます．

<img src="https://latex.codecogs.com/gif.latex?\vec{V}(r_{kj},\dot{\vec{x}}_{kj})=(1&plus;\cos&space;\theta_{kj})&space;f(r_{kj})&space;\vec{n}_{kj}" title="\vec{V}(r_{kj},\dot{\vec{x}}_{kj})=(1+\cos \theta_{kj}) f(r_{kj}) \vec{n}_{kj}" />

3つの項の掛け算で表されています．
１番目の
<img src="https://latex.codecogs.com/gif.latex?(1&plus;\cos&space;\theta_{kj})" title="(1+\cos \theta_{kj})" />
と3番目の
<img src="https://latex.codecogs.com/gif.latex?\vec{n}_{kj}" title="\vec{n}_{kj}" />
は後で述べます．

上式の真ん中にある
<img src="https://latex.codecogs.com/gif.latex?f(r_{kj})" title="f(r_{kj})" />
が先に述べたOV関数の性質を表しています．  


<img src="https://latex.codecogs.com/gif.latex?f(r)=\alpha&space;(\tanh(\beta(r-b))&plus;c)" title="f(r)=\alpha (\tanh(r-b)+c)" />

この関数はs字型関数と言われたり，シグモイド型関数と呼ばれたりします．




