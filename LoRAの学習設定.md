# ハイパーパラメータ

**ハイパーパラメータとは**

ここでは学習の際に設定する、いろいろな値のことを指すこととする。

## 学習率 / Learning Rate
1回の学習ステップで、どれぐらいパラメータを調整するかについての数値。LoRAの学習では通常、1e-4から5e-7程度が用いられる傾向がある。学習率の設定に関して色々な意見が見受けられるが、最終的な結論は「設定しない」で一致しているように考えられる。

AdaFactorまたはDAdaptaionなどのOptimizerを用いることで、自動的にlr(Learning Rate)が修正されるような学習方法にするとよい。

(なお、DAdaptationのlr推奨値は1.0)

## Network
sd-scriptsのNetworkに関しては、本家を見るとよい。
[sd-scripts 学習できるLoRAの種類](https://github.com/kohya-ss/sd-scripts/blob/main/docs/train_network_README-ja.md#%E5%AD%A6%E7%BF%92%E3%81%A7%E3%81%8D%E3%82%8Blora%E3%81%AE%E7%A8%AE%E9%A1%9E)

簡単に解説すると、LoRA-LierLa(UI上ではLoRA), LoRA-C3Lier、DyLoRAの主に3種類がある。LoConやLoHAもあるが、現在は基本的にsd-scriptsで提供されるネットワークで十分精度が出るように見受けられる。左から右になるにつれて構造が複雑である。

また、それとは別にパラメータ数(というか、次元数?)というものもある。これは、ネットワークの構造を指すのではなく、ネットワーク(ここで示すのはLoRA)の大きさのことを指している。

パラメータ数が大きい(UIの場合はLargeと表示される)ものを使用する場合、学習ステップが少なくても良い精度が出ることを期待できる傾向がある。しかし、極端に大きいからといってよいLoRAになるというわけではない。

## Optimizer
おすすめはAdaFactor。ただし、VRAM(GPUメモリ)の消費が激しい。

DAdaptationも、AdaFactorと同様に学習率の調整を行ってくれる。こちらは、lr_schedulerを設定できる利点がある。なお、DyLoRAには対応していない。

Adamは軽くて学習も早い。が、過学習しがち。

## lr_scheduler
ステップ数を重ねていくごとにlrをどのように設定するかについての値。デフォルトはconstantで定数。ずっと同じである。おすすめはcosine_with_restarts。学習終盤につれてlrが下がるほうが、最終的な細かいディティールなども考慮してくれる分良い調整が行われているように見受けられる。

## steps
何回学習の処理を行うかについて。たとえば、BatchSizeが2の場合は、画像を2枚学習することで1stepとみなされる。

Epochで指定する場合は、データセットを何周するかでstep数が変わる。`images_count / batch_size * epoch = steps`となる。

ネットワークの種類や学習する画像の枚数によって推奨値は変わるが、通常12000stepもあればかなり高精度のものが作れる。少ない場合は数百で済むらしい。情報求ム。





