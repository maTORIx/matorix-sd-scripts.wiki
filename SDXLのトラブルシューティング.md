# AUTOMATIC1111/stable-diffusion-webui
## Embeddingsが認識されない。
```
AssertionError: embedding file has multiple terms in it
```
みたいなのが出てきて、embeddingsを使いたいのに使えない問題。

この問題はおそらくすぐに対応されるが、いちおう`dev`ブランチに移動すれば動作した。

```
cd stable-diffusion-webui
git pull
git checkout dev
./webui-user.bat
```
こんな感じで動かせば、動作する。

devブランチを使用するため、ほかに予期せぬバグが発生してしまう可能性がある。戻したいときは`git checkout master`で復帰可能。

自分が使用したのは`5a38a9c0eea7f8c77585fcb97c51bf0e103e706e`


[参考](https://github.com/AUTOMATIC1111/stable-diffusion-webui/issues/12165)

なお、SD1.5系でも特定のextentionにより同様のエラーが発生している模様。

## Hypernetworkの学習が動作しない
SDXLは現在(2023/08/07)未対応の模様。

## 人体が二重に描写されてしまう

生成画像が正方形ではない場合に発生しやすい。

https://www.reddit.com/r/StableDiffusion/comments/15c3rf6/sdxl_resolution_cheat_sheet/

上記のResolutionCheatSheetを参考にするとよい
