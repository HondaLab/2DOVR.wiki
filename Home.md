Welcome to the 2DOVR wiki!


## 2次元最適速度(Optimal velocity) モデル
j番目のロボット（粒子）の位置を 
<img src="https://latex.codecogs.com/gif.latex?\vec{x}_j(t)" />
と表すと，
2次元OVモデルは下記の運動方程式で記述されます．

<img src="https://latex.codecogs.com/gif.latex?\ddot{\vec{x}}_j(t)=a\left\{\sum_k&space;\vec{V}(\vec{r}_{kj},\dot{\vec{x}}_j)-\dot{\vec{x}}_j(t)&space;\right\}" />

つまり，加速度を自己の速度と最適速度の差から決めるというモデルです．
<img src="https://latex.codecogs.com/gif.latex?a" />
を感応度とよびます．
感応度が正である場合，自己の速度を目標値，つまり最適毒度に近づけるように加速度を調節するモデルです．

## 最適速度関数
<img src="https://latex.codecogs.com/gif.latex?\vec{V}(r_{kj},\dot{\vec{x}}_{kj})=(1&plus;\cos&space;\theta_{kj})&space;f(r_{kj})&space;\vec{n}_{kj}" title="\vec{V}(r_{kj},\dot{\vec{x}}_{kj})=(1+\cos \theta_{kj}) f(r_{kj}) \vec{n}_{kj}" />

<img src="https://latex.codecogs.com/gif.latex?f(r)=\alpha&space;(\tanh(r-b)&plus;c)" title="f(r)=\alpha (\tanh(r-b)+c)" />

<img src="https://latex.codecogs.com/gif.latex?f(r)=\alpha (\tanh(r-b)+c)" />
