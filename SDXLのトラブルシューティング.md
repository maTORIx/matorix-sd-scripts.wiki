# トラブル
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

[参考](https://github.com/AUTOMATIC1111/stable-diffusion-webui/issues/12165)

なお、SD1.5系でも特定のextentionにより同様のエラーが発生している模様。
