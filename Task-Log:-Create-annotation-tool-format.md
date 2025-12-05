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

## 知識メモ

### `Type[]`

```python
dataset_cls: Type[AnnotationToolDataset]
```

Type は、Pythonの型ヒントにおいて「クラスオブジェクトそのもの」を指し示すために使われます。

AnnotationToolDataset と Type[AnnotationToolDataset] の違いは以下の通りです。

- variable: AnnotationToolDataset: variable は AnnotationToolDataset クラスのインスタンス（例: AnnotationToolDataset() によって作られたオブジェクト）であることを示します。

- variable: Type[AnnotationToolDataset]: variable は AnnotationToolDataset クラスそのもの（またはそのサブクラス、例えば DeepenDataset）であることを示します。
このコードでは、create_annotation_tool_format 関数が dataset_cls という引数を受け取ります。

そして、関数内ではそのクラスのクラスメソッド create_from_info を呼び出しています。

このように、インスタンスではなくクラス自体を引数として渡し、そのクラスが持つメソッド（この場合はクラスメソッド）を呼び出すために Type[...] という型ヒントが使われています。これにより、型チェッカーは dataset_cls がクラスであり、create_from_info メソッドを持っていることを正しく理解できます。

### `from __future__ import annotations`

`from __future__ import annotations` は、Pythonの型ヒントで「前方参照」を有効にするために記述されています。

これにより、まだ定義されていないクラスや、定義中のクラス自身を型ヒントとして使用できるようになります。

```python
@dataclass(frozen=True)
class Deepen3DBBoxFields:
...
    @classmethod
    def from_global_t4box(cls, global_box: T4Box3D) -> "Deepen3DBBoxFields":
...
```

`from_global_t4box` メソッドは、`Deepen3DBBoxFields`クラスのインスタンスを返しますが、この時点ではまだ`Deepen3DBBoxFields`クラスの定義が完了していません。

`from __future__ import annotations`がない場合、このようなコードはNameErrorを引き起こします。この一行を追加することで、Pythonは型ヒントを文字列として解釈し、実行時のエラーを防ぐことができます。

## 12/04 TODO

TODO

- ANNOTATION_TOOL_CLASSESの処理
  - ポリモーフィズムを使えるという意味では良い。
  - strからclassへのmapping方法が微妙。
- _load_infoを関数として切り出すか否か

DONE
- 日本語コメントを除去する
- print -> logger
- _build_scene_annotationsがごついので、分割したい
  - 方針: データ構造に、データ構造を処理する処理を紐付ける: カプセル化
  - Deepen3DBBoxFieldsに、T4Box3Dからloadするメンバ関数を追加
  - AWMLInfoに、frameごとのlist[T4Box3D]を作成するメンバ関数を追加
- deepen file nameの処理
  - https://github.com/tier4/AWML/pull/139#discussion_r2576479517

## 12/03 変更点

- 「non annotated t4の名前(ディレクトリ名)とdeepen idの対応関係」を受け取って、deepen datasetの作成を行うように変更
  - `dict[non annotated t4 name, deepen id]` を引数として受け取り、`dict[deepen id, deepen json path]`を出力するような関数を追加
- `dict[non annotated t4 name, deepen id]`はyamlとして渡す

### 要件

- 1. --dataset-idの代わりに、non annotated t4 nameとdeepen idのマッピングを定義したYAMLファイルを受け取るようにする。
- 2. info.pklには、YAMLで指定された各non annotated t4 name（ディレクトリ）が含まれている。
- 3. 各non annotated t4 nameのデータに対し、`Pseudo_` prefixをつけてdeepen.jsonを作成する。
  - e.g.
    - non annotated t4 name: `DB_J6Gen2_2025-04-09_11-34-42_11-35-0`
    - deepen id: uuid
    - deepen.jsonの名前: `Pseudo_DB_J6Gen2_v2_2025-04-09_11-34-42_11-35-0.json`
- 4. 最終的に{deepen id: deepen json path}の辞書を出力する。

ただし、non annotated t4 nameとdeepen idのマッピングを定義したYAMLファイルが引数になければ、info.pklに含まれる全てのnon annotated t4 nameを対象にして、deepen.jsonを`Pseudo_` prefix付きで生成する。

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

### 設計

#### main関数

- 責務: 引数解釈、IDマッピングの準備、処理の呼び出し、最終出力。
- フロー:
--dataname-to-anntool-id (YAML) を読み込み、IDマップを準備する。なければ作成する。
create_annotation_tool_formatを呼び出す。この関数に全ての処理を委任する。
結果としてlist[AnnotationToolDataset]を受け取る。


##### create_annotation_tool_format の修正

```python
annotation_tool_format_dataset: list[AnnotationToolDataset] = create_annotation_tool_format(
    info_path=args.input, output_dir=args.output_dir, output_format=args.output_format, dataname_to_anntool_id=dataname_to_anntool_id,
)
```

- 引数として info_path, output_dir, output_format, そしてオプショナルな dataname_to_anntool_id を受け取ります。

- ステップ1: データの読み込みとグループ化
AWML3DInfo.load(info_path) を呼び出し、データセットごとにグループ化された list[AWML3DInfo] を取得します。

- ステップ2: IDマッピングの準備
  - 引数 dataname_to_anntool_id が None の場合、list[AWML3DInfo] をループし、各 awml_info.source_dataset_name をキーとして uuid を生成し、IDマップをここで完成させます。
- ステップ3: 変換と保存の実行
  - list[AWML3DInfo] をループし、各 awml_info オブジェクトに対して以下を実行します。
    - IDマップから tool_id を取得します。
    - AnnotationToolDataset.create_from_info を呼び出し、変換と保存を行います。
- ステップ4: 結果の返却
  - 生成された AnnotationToolDataset オブジェクトのリストを返します。

#### awml_info.py の修正

- AWMLInfo に t4_dataset_name: str 属性を追加します。
- AWML3DInfo.load_from_info が list[AWML3DInfo] を返すように実装します（単一パスでのグループ化ロジックを含む）。

#### annotation_tool_dataset.py の修正

-  AnnotationToolDataset に以下のメンバ変数を追加します。
  - t4_dataset_id(旧dataset_id)
  - ann_tool_id(annotation_tool_idの方が良いかな？)
  - ann_tool_file_path

- DeepenDataset に create_from_info ファクトリメソッドを実装し、その中でオブジェクト生成とファイル保存を行うようにします

### 変更戦略

1.  **引数パーサーの更新 (`parse_args`)**
    *   `--dataset-id`引数を廃止し、代わりに`--dataname-to-anntool-id`というYAMLファイルのパスを任意で受け取る引数を追加します。

2.  **データ読み込みクラスのリファクタリング (`AWML3DInfo`)**
    *   `AWML3DInfo.load`から`dataset_id`での絞り込み処理をなくします。infoファイル内のすべてのデータを読み込み、t4_datasetの名前（ディレクトリ名）をキーとしてデータを整理した`list[AWMLInfo]`を返すように変更します。


3. dataname_to_anntool_id

- dataname_to_anntool_idがなければ、infoファイルに含まれるすべてのt4_dataset名を処理対象とします。annotaion_tool_idはuuidを生成して付与します

4.  **`DeepenDataset`クラスの更新**
  - `load_from_info`を`create_from_info`に変更し、jsonのsaveを行うことを責務に含めていると明示します。
  - `create_from_info`の中で、`Pseudo_<t4_dataset名>.json`という命名規則でファイルを保存します。

5.  **メイン変換ロジックの更新 (`create_annotation_tool_format`)**

- この関数は、info.pklとIDマッピングを元に、データセットごとのAnnotationToolDatasetオブジェクトを生成し、リスト (list[AnnotationToolDataset]) として返す責務を持つ。


create_annotation_tool_format の中での処理フロー

```python

# load awml datasets
awml_datasets: list[AWMLInfo] = AWML3DInfo.load(info_path=args.input)

if not dataname_to_anntool_id:
    # info.pklに含まれるすべてのt4_dataset名を取得し、uuidを生成して対応付ける
    dataname_to_anntool_id = {
        t4_name: str(uuid.uuid4()) for t4_name in awml_datasets.get_all_t4_dataset_names()
    }

annotation_tool_format_dataset: list[AnnotationToolDataset] = convert_pseudo_to_annotation_tool_format(
    awml_datasets: list[AWMLInfo]=awml_datasets, output_dir=args.output_dir, output_format=args.output_format, dataname_to_anntool_id=dataname_to_anntool_id,
)
```