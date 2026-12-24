# MiterSill — SVG鋭角線結合のデザイン検証

[配布ZIPをダウンロード](./MiterSill-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


同じstroke-miterlimitでも、角が鋭くなると突起の長さが増し、しきい値を超えた瞬間にbevelへ切り替わります。尖った形を残したいバッジと、境界の内側に収めたいバッジでは、同じ設定でよいとは限りません。

MiterSillは承認済みのmiter／bevel設定から、実効結合、インク外接矩形、塗る／塗らない保護点を満たす**共有レシピ数、変更費用、変更箇所数を最小化**します。合成8個のバッジで7→3設定、15違反→0、費用14/18。予算12では4設定。

## 試す

examples/card.pdf、examples/studio/review.html。Inkscapeで examples/studio/before と after の単品SVGを開くと、編集可能な線のまま比較できます。candidates.svg は全候補を独立セルに並べた実線、ideal.svg は数式から求めた塗り輪郭です。examples/native の輪郭は実Inkscapeのstroke-to-pathで変換した結果です。

Python 3.10+（標準ライブラリのみの計画器）。Inkscape 1.4、fontTools、Pillow、NumPy、ReportLab（ネイティブ検証・PDF）。

```sh
python3 mitersill.py examples/studio.json my_review
```

新規ディレクトリを指定。plan.json、review.html、候補／理想輪郭モンタージュSVG、旧単品SVG、PASS時だけ新単品SVG。終了0=PASS、3=HOLD、1=不正入力/I/O。HOLDは有限候補中の不適合を示します。

## 入力

- title、size=[W,H]（128〜512px）、budget（0〜300）。recipes（1〜10）: id（英字開始ASCII英数字/下線、30文字以下）、join=miter/bevel、limit4（miterなら4〜64=1〜16、bevelならnull）。重複設定禁止。
- items（1〜12）: id、points（セル内の整数座標3点、開いた2辺、正の整数ユークリッド長、非共線）、width4（4〜128、1/4px）、safe=[left,top,right,bottom]（許容するインク外接矩形）、want_join=miter/bevel/either（実効結合）、probes（0〜8個: point2=[2x,2y]、ink=true/false）、old、locked、choices=[{recipe,cost}]（0〜100、旧0）。
- 角結合の内側交差が端部にかからないよう、各辺長は内側交差の投影距離＋半線幅より長くしてください。全候補のインクは独立検証セル内に収まる必要があります（safeはさらに制約する内側矩形）。最大80候補。
- 点の境界判定を浮動小数点やアンチエイリアスに依存させないため、理想インク境界から1/32px以下のプローブは不適合。外接矩形の境界一致は理想幾何上許容。比としきい値は二乗の有理数で厳密比較。
- 最小化順：異なる設定数、費用、変更箇所数、入力順ID辞書順。ロックは旧設定固定。

## 対象

軸に依らない孤立した2直線、一定線幅、butt端、miter／bevelのみ。変形、非整数長の辺、複数結合、曲線、閉経路、ダッシュ、丸結合、miter-clip、クリップ、マーカー、任意既存SVG編集、他アプリや物理印刷、全スケール画素一致は対象外。ベクター形状の理想計算と、ネイティブ輪郭／描画の誤差を別々に記録しています。METHODS.md・VERIFICATION.md参照。合成データのみ、MIT、非公開。
