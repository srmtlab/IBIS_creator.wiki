IBIS CREATOR API 仕様書
===
IBIS CREATORのAPIはRESTful APIの仕様に準拠しています．
- GETメソッド : リソースの取得（複数・一部）
- POSTメソッド : リソースの作成
- PUTメソッド : リソースの更新（全部）
- PATCHメソッド : リソースの更新（一部）
- DELETEメソッド : リソースの削除

# テーマ
## リソースの取得
- Httpメソッド : GET
- URL : /api/themes/
- 検索クエリー : 
   - id : テーマのID
   - name : テーマの名前
- レスポンス
   - theme_id: テーマのID
   - theme_name: テーマ名
   - theme_description: テーマの説明
   - root_node_id: ルートノードのID

## リソースの作成
- Httpメソッド : POST
- URL : /api/themes/
- パラメーター : 
   - theme_name : テーマ名
   - theme_description : テーマの説明
   - root_node_name : テーマ作成時に作成されるルートノード名, この項目は必須ではありません．
   - root_node_description : テーマ作成時に作成されるルートノードの説明, この項目は必須ではありません．
- レスポンス
   - theme_id: テーマのID
   - theme_name: テーマ名
   - theme_description: テーマの説明
   - root_node_id: ルートノードのID

## リソースの更新
- Httpメソッド : PUT, PATCH
- URL : /api/themes/{theme id}/
- パラメーター : 
   - theme_name : テーマ名
   - theme_description : テーマの説明
- レスポンス
   - theme_id: テーマのID
   - theme_name: テーマ名
   - theme_description: テーマの説明
   - root_node_id: ルートノードのID

# ノード
## リソースの取得
- Httpメソッド : GET
- URL : /api/nodes/
- 検索クエリー : 
   - id : ノードのID
   - name : ノードの名前
   - type : ノードの種類
   - theme_id : テーマID
- レスポンス
   - node_id : ノードのID
   - node_name : ノード名
   - node_type : ノードの種類
   - node_description : ノードの説明
   - parent_node_id: 親ノードのID
   - child_nodes_id: 子ノードのID
   - theme_id: ノードが属するテーマのID

## リソースの作成
- Httpメソッド : POST
- URL : /api/nodes/
- パラメーター : 
   - node_name: ノード名
   - node_type: ノードの種別
   - node_description: ノードの説明，この項目は必須ではありません．
   - parent_node_id: 親ノードのID．
   - theme_id: テーマID．
- レスポンス
   - node_id : ノードのID
   - node_name : ノード名
   - node_type : ノードの種類
   - node_description : ノードの説明

## リソースの更新
- Httpメソッド : PUT, PATCH
- URL : /api/themes/{node id}/
- パラメーター : 
   - node_name : ノード名
   - node_type : ノードの種別
   - node_description : ノードの説明
- レスポンス
   - node_id : ノードのID
   - node_name : ノード名
   - node_type : ノードの種類
   - node_description : ノードの説明
   - parent_node_id: 親ノードのID
   - child_nodes_id: 子ノードのID
   - theme_id: ノードが属するテーマのID

## リソースの削除
- Httpメソッド : DELETE
- URL : /api/themes/{node id}/

# 関連情報
## リソースの取得
- Httpメソッド : GET
- URL : /api/nodes/
- 検索クエリー : 
   - id : 関連情報のID
   - title : 関連情報の名前
   - url : 関連情報のURL
   - node_id : ノードのID
