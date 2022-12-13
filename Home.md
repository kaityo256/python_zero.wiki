# TODO

## 12月13日の重版にあたって修正する点

### NumPyとSciPyの使い方

課題の「６. 画像の低ランク近似」の「画像を特異値分解により低ランク近似する関数を実装しよう。6つ目のセルに以下を入力せよ。」の直後のコード

```py
sr = np.matrix(linalg.diagsvd(s[:rank], rank, rank))
```

とあるのを

```py
sr = np.diag(s[:rank])
```

に修正。

```py
b = np.asarray(ur * sr * vr)
```

とあるのを

```py
b = ur @ sr @ vr
```

に修正。
