[Active Record クエリインターフェイス](https://railsguides.jp/active_record_querying.html)

### よく使用する構文
```
# 指定したIDのユーザを取得する
@user = User.find(params[:id])

# 指定したテーブルの全レコードを消去する
User.destroy_all
```

### ユーザに紐づく画像一覧を取得
```
# User.rb
class User < ApplicationRecord
  has_many :images, dependent: :destroy
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable
end
```
```
### Image.rb
class Image < ApplicationRecord
  belongs_to :user
  validates :user_id, presence: true
  validates :title, presence: true, length: { maximum: 32 }
  mount_uploader :image, ImageUploader
end
```
```
### user_controller.rb
@user = User.find(params[:id])
@image = @user.images
```

### 生SQLの書き方例
```
  def show
    # ユーザに紐づく画像一覧を取得
    query = <<-SQL.strip_heredoc
     SELECT t1.id,
            t1.title,
            t1.image,
            t2.category_name
       FROM images t1
       LEFT OUTER JOIN categories t2
         ON t1.category_id = t2.id
      WHERE t1.user_id = ?
       ;
    SQL

    @image = Image.find_by_sql([query, params[:id]])
  end
```