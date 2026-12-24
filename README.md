# ColorDomainDock | 色境界を守るBlenderカラー属性整理

[配布ZIPをダウンロード](./ColorDomainDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


低ポリゲーム素材で色を面コーナーごとに持たせると、同じ頂点に同じ値が多数複製されます。しかしPOINTへ統合すると面境界の色やαが意図せず変化することがあり、BYTE_COLORへ変換すると精密な色が丸められます。このツールは元の三角形・頂点を分割せず、作者が指定した色誤差・変更費・容量条件を満たす格納方式を有限候補から比較します。

## 使い方

Python 3.12（計画部分は標準ライブラリのみ）、Blender 4.3.2で動作確認。ネット不要。

```sh
python3 colordock.py examples/atlas.json my-review
```

my-review/plan.jsonには採用方式、属性値、コーナー再構成値、誤差、候補が入ります。review.htmlは閲覧用。解がなければHOLD（終了3）、入力や出力エラー1、候補あり0。既存出力を上書きしません。

同梱 examples/atlas/specimen.blend をBlenderで開き、シーンbefore/afterを切り替えてください。カメラ上段は実RGB属性、下段は実α属性を白黒で表示します。実際の頂点・面ループ、評価済み行列、ShaderNodeVertexColor、保存後の属性値を実Blenderで読んだ証跡と、CPU Cycles描画結果を同梱。既存の.blendを読み替えたり編集したりするツールではありません。

自分用の合成入力を作る際はexamples/atlas.jsonを複製してください。CLIはまず検討表を出力します。実現物生成はtests/native.pyの同梱例用実装です。汎用既存ファイルImporter/Exporterは未実装です。

## 入力

- meshes: 1〜8メッシュ。2次元整数頂点（全頂点が使用される）、非退化三角形と、各三角形の3頂点順に並んだRGBA配列。
- cornersのRGBは0..65535の標準sRGB符号値。αは0..65535の線形値。HDR/負値は範囲外。
- toleranceは各コーナーで許す最大1チャンネル整数誤差、0..1024。0は保護。光や最終画面の色差ではありません。
- choices: PointByte, CornerByte, PointFloat, CornerFloatから選ぶ有限候補。change_costは方式ごとの作者指定費。元は常にCORNER FLOAT_COLOR。元方式をchoicesから除外可能。
- budget: 合計変更費上限、max_bytes: 論理属性バイト上限。頂点は分割・追加しません。

各方式でPOINTなら頂点につながる全コーナー、CORNERなら各コーナー単独の許容区間を求め、FLOATは16-bit整数格子、BYTEは257刻みの格子内で総絶対誤差最小値を選びます。全メッシュで論理格納バイト・変更費・誤差・変更方式数・作者の候補順をこの順で最小化。詳しくはMETHODS.md。

## 合成例

- atlas: 1,536→312論理バイト（79.7%減）、費9。連続色/許容差あり色はPOINT BYTE、硬い境界はCORNER BYTE、精密色はPOINT FLOAT。許容差ありメッシュだけ実描画差（5,632px、最大1/255）。
- budget: 変更費4、768論理バイト、整数色差0、実RGBA比較一致。
- pinned: 保護した方式を維持、660バイト、費6。
- alpha: RGBが頂点ごとに同じでもα境界があるのでCORNER BYTE、384→96。実描画一致。
- cap_hold / grid_hold: 容量上限またはBYTE格子に入らない保護色のためHOLD。

論理バイトは要素×4または16です。.blendの圧縮容量、GPUメモリ、読み込み時間とは異なります。元BLENDに含んでいない属性や機能は保証しません。

## 色の重要な実測

Blender 4.3.2のFLOAT_COLOR.color_srgb getterでは、標準式でlinearへ書いた65,536階調中47,544階調が最大7/65535異なることを確認しました。一方、実linear値を標準sRGB式へ独立再変換すると整数階調は全65,536一致し、BYTEの256階調も一致しました。元の線形値が欠損したとは単純に言えません。本計画は標準式で再符号化した整数値を基準にし、getter差は別途報告します。αは標準式を通さず線形で評価。

厳格RGBA同一性が必要ならreceipt.jsonのstrict_rasterがHOLD_RENDERの候補を採用しないでください。実画素が一致した例も他の色管理やレンダラー、GPU、複雑なマテリアルの同一性は未検証です。

検証再現: bash tests/verify_release.sh /新規フォルダ。Blender 4.3.2、Pillow、NumPy、ReportLabで同環境確認。全ソース、合成例、ネイティブ証跡、証拠PDF、MITを同梱。docs: [Blender FloatColorAttributeValue 4.3](https://docs.blender.org/api/4.3/bpy.types.FloatColorAttributeValue.html), [ByteColorAttributeValue 4.4](https://docs.blender.org/api/4.4/bpy.types.ByteColorAttributeValue.html), [Attribute domains](https://docs.blender.org/manual/en/5.0/modeling/geometry_nodes/attributes_reference.html)。標準の属性変換操作を置換せず、許容色誤差・変更費・格納量の事前比較を補助。公開・課金なし。
