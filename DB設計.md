# テーブル一覧  
## 1.商品情報テーブル　product information　
- ID　id int pk/autoIncreament  
- 商品ID　product_id int fk(products.id)  
- 商品名称  name  string
- キーワード　key_words  
- カテゴリID　category_id int  
- 発送状況　delivery_id int  
- 販売状況 sale_status int  
- 在庫情報 Stock information int
- 作成時間　created datetime default:now  
- 更新時間　updated datetime  
- 削除フラグ　del_flg　smallint default:0  