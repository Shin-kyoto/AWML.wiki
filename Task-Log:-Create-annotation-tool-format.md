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

