# テーブル一覧  
## 1.商品情報テーブル　　
- ID　id int pk/autoIncreament  
# メルカリ検索情報テーブル・merukari_rules  
- ID　id int pk/autoIncreament  
- 商品ID　product_id int fk(products.id)  
- キーワード　key_words longtext  
- カテゴリID　category_id int  
- 商品状態 product_status int  
- 発送状況　delivery_id int  
- 販売状況 sale_status int  
- 作成時間　created datetime default:now  
- 更新時間　updated datetime  
- 削除フラグ　del_flg　smallint default:0  