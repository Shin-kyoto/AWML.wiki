# Create annotation tool format

## 新設計

- AWMLInfo classとAnnotationToolDataset classを用意
- AWMLInfo
  - utils/dataclassに格納する
  - 継承してAWML3dInfoにする

- AnnotationToolDataset
  - AnnotationToolDataset class側に、AWMLInfoからの読み込み関数(load_from_info)を用意
  - save()を呼ぶと、annotation formatで保存する
  - AnnotationToolDatasetから継承するclass: DeepenDataset, SegmentsAIDataset

- DeepenDataset
  - load_from_info()
    - AWMLInfo classから読み込んでDeepenDatasetを作成
    - 既存のget_scenes_anno_dictと同じ機能を提供
  - save()を呼ぶと、deepen.jsonが保存される
    - 既存のsave_deepen_jsonと同じ機能を提供

## 12/03 変更点

- 「non annotated t4の名前(ディレクトリ名)とdeepen idの対応関係」を受け取って、deepen datasetの作成を行うように変更
  - `dict[non annotated t4 name, deepen id]` を引数として受け取り、`dict[deepen id, deepen json path]`を出力するような関数を追加
- `dict[non annotated t4 name, deepen id]`はyamlとして渡す

### 要件

- 1. --dataset-idの代わりに、non annotated t4 nameとdeepen idのマッピングを定義したYAMLファイルを受け取るようにする。
- 2. info.pklには、YAMLで指定された各non annotated t4 name（ディレクトリ）が含まれている。
- 3. 各non annotated t4 nameのデータに対し、`Pseudo_` prefixをつけてdeepen.jsonを作成する。
  - e.g.
    - non annotated t4 name: `DB_J6Gen2_v2_1_Shiojiri_kids_x2_dev_b3902d62-9777-496d-846b-39c3db7b9dcf_2025-04-09_11-34-42_11-35-0`
    - deepen id: uuid
    - deepen.jsonの名前: `Pseudo_DB_J6Gen2_v2_1_Shiojiri_kids_x2_dev_b3902d62-9777-496d-846b-39c3db7b9dcf_2025-04-09_11-34-42_11-35-0.json`
- 4. 最終的に{deepen id: deepen json path}の辞書を出力する。

ただし、non annotated t4 nameとdeepen idのマッピングを定義したYAMLファイルが引数になければ、info.pklに含まれる全てのnon annotated t4 nameを対象にして、deepen.jsonを`Pseudo_` prefix付きで生成する。
