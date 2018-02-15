# テーブル一覧  
## 1.商品情報テーブル　products
- ID　id int pk/autoIncreament  
- 商品ID　product_id int fk(products.id)  
- 商品名称  name  string
- 画像ID　img_id int
- カテゴリID　category_id int  
- 発送状況　delivery_id int  
- 販売状況 sale_status int  
- 在庫情報 Stock information int
- 作成時間:created_at timestamp
- 更新時間:updated_at timestamp
- ソフト削除:deleted_at   
## 2.カテゴリテーブル　categories  
- ID: id int pk/autoIncreament
- カテゴリ： category string
- 親カテゴリ: parent_id int
- 作成時間:created_at timestamp
- 更新時間:updated_at timestamp
- ソフト削除:deleted_at  
## 3.ユーザーテーブル users  
- ID: id int pk/autoIncreament  
- ログインの名前: name string  
- E-Mail： email string unique()  
- 暗証番号: password string  
- 暗証番号を探す: remember_token varchar(100)  
- 作成時間:created_at timestamp  
- 更新時間:updated_at timestamp  
- ソフト削除:deleted_at  
