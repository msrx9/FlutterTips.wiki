# Body領域に同じ高さのコンテナ二つ配置する


## メモ

### 単純に50％指定はできない

<img width="456" src="https://user-images.githubusercontent.com/42940731/142827845-9996419b-7c92-48aa-ba26-5b0f73d14e18.png">

```
final double devHeight = MediaQuery.of(context).size.height;
:
Container(
    width: devWidth,
    height: devHeight * 0.5,
    color: Colors.amber
  ),
```
高さや幅のサイズは`* 0.5`という形で指定することが可能。
しかし、デバイスサイズの50%となるため、AppBarやフッターの考慮は入らない。

なので、`Expanded`ウィジェットを利用するとColumn内でみっちりとなるようにContainerを配置することができる。
割合は`flex`にて指定。

```
        body: Column(
          children: [
            Expanded(child: Container(color: Colors.amber), flex: 5),
            Expanded(child: Container(color: Colors.blue), flex: 5),
          ],
        ));
```

<img width="500" alt="スクリーンショット 2021-11-22 18 24 39" src="https://user-images.githubusercontent.com/42940731/142835888-d906720a-a3c0-406f-b7fb-d8df9ddfe6e0.png">


## 参考

- [【Flutter】画面分割、パーセントで幅指定【日本語】](https://kehalife.com/flutter-layout1/)
- [【Flutter】Expanded vs Flexible](https://qiita.com/kalupas226/items/5aa41ca409730606000f)