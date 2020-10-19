[Active Record クエリインターフェイス](https://railsguides.jp/active_record_querying.html)

* 指定されたidのユーザを取得
```
@user = User.find(params[:id])
```

* ユーザに紐づく画像一覧を取得
```
# User.rb
class User < ApplicationRecord
  has_many :images, dependent: :destroy
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable
end
```
```
# Image.rb
class Image < ApplicationRecord
  belongs_to :user
  validates :user_id, presence: true
  validates :title, presence: true, length: { maximum: 32 }
  mount_uploader :image, ImageUploader
end
```
```
# user_controller.rb
@user = User.find(params[:id])
@image = @user.images
```