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

# ノード
## リソースの取得
- Httpメソッド : GET
- URL : /api/nodes/
- 検索クエリー : 
   - id : ノードのID
   - name : ノードの名前
   - type : ノードの種類
   - theme_id : テーマID

# 関連情報
## リソースの取得
- Httpメソッド : GET
- URL : /api/nodes/
- 検索クエリー : 
   - id : 関連情報のID
   - title : 関連情報の名前
   - url : 関連情報のURL
   - node_id : ノードのID
