# テーブル一覧  
## 1.商品情報テーブル　products
- ID　id int pk/autoIncreament  
- ユーザーID　user_id int　　
- ユーザー名称　user_name string
- 商品ID　product_id int fk(products.id)  
- 商品名称  name  string
- 画像ID　img_id int
- カテゴリID　category_id int  
- 発送状況　delivery_id int  
- 販売状況 sale_status int  
- 在庫情報 Stock information int
- 作成時間　created datetime default:now  
- 更新時間　updated datetime  
- 削除フラグ　del_flg　smallint default:0    
## 2.　