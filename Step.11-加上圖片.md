### fix admin/items/edit.html.erb

fix `app/views/dashboard/admin/items/edit.html.erb`
```html
<h1>Editing Item</h1>

<%= form_for @item, :url => dashboard_admin_item_path, method: :patch  do |f| %>
  名稱： <%= f.text_field :name %><br>
  價格： <%= f.number_field :price %><br>
  圖片： <%= f.file_field :cover %><br>
  <button type="submit" >送出</button>
<% end %>
```

### fix admin/items/index.html.erb

為了讓圖片顯示出來，列表下也有必要有圖片

fix `app/views/dashboard/admin/items/index.html.erb`
```html
<h1>產品列表</h1>

<table>
  <thead>
    <tr>
      <th>id</th>
      <th>圖片</th>
      ...
      ...
    </tr>
  </thead>

  <tbody>
    <% @items.each do |item| %>
      <tr>
        <td><%= item.id %></td>
        <td><%= image_tag item.cover.url(:icon) %></td>
        ...
        ...
        ...
      </tr>
    <% end %>
  </tbody>
</table>
```

### 設定missing.jpg

然後重整`localhost:3000/dashboard/admin/items`，我們可以看到index view裡所有圖片都是missing，我們用chrome工具檢查元素，可以看到預設是使用`/images/icon/missing.png`
```html
<img src="/images/icon/missing.png" alt="Missing">
```

所以我們去辜狗找一張圖片來放吧，我使用的是[icon-question](http://missingmiddlehousing.com/wp-content/uploads/2015/04/icon-question.png)這張圖片

先創建資料夾，create `jccart/public/images/icon`

然後把剛剛抓的圖片放到這資料夾下，並且改名為`missing.png`
```
jccart/public/images/icon

mv icon-question.png missing.jpg
```

### fix iterm model 來改變圖片設定

現在我們把icon設定成`jpg`檔，可是我們剛剛用chrome工具查到的是使用`png`檔，我們可以去iterm model改他

fix `app/models/iterm.rb`
```rb
class Item < ActiveRecord::Base
  belongs_to :cate

  has_attached_file :cover,
      styles: {
        original: "1024x1024>",
        cover: "300x300>",
        icon: "150x150#"
      },  #style很重要，取決於你要幾張圖片
      default_url: "/images/missing.jpg"
  validates_attachment_content_type :cover, content_type: /\Aimage\/.*\z/
end
```

原本的`default_url`如下
```
default_url: "/images/:style/missing.jpg"
```
這樣的寫法是從`style`裡取`icon`

現在我們把它拿掉變成
```
default_url: "/images/missing.jpg"
```

所以我們也要把`missing.jpg`他的路徑從`public/images/icon/missing.jpg`改成`public/images/missing.jpg`，然後再重整`localhost:3000/dashboard/admin/items`，我們的圖片就能work了

### 在view裡設定圖片大小

由於我一開始找的圖片就是`150x150`沒法體會到太大張的困擾，所以我們來找第二張圖片玩玩吧。我找了一個`200x200`的[X圖片](https://d30y9cdsu7xlg0.cloudfront.net/png/275465-200.png)，然後命名為`missing2.jpg`

一樣去改`app/models/iterm.rb`，改成`efault_url: "/images/missing2.jpg"`，然後再重整`localhost:3000/dashboard/admin/items`，可以明顯感受到他圖片變大了

接著我們去修改`app/views/dashboard/admin/items/index.html.erb`
```html
<tbody>
  <% @items.each do |item| %>
    <tr>
      <td><%= item.id %></td>
      <td><%= image_tag item.cover.url(:icon), :width => 150, :height => 150 %></td>
      ...
      ...
</tbody>
```
再重整`localhost:3000/dashboard/admin/items`，圖片順利變小

###  測試上傳圖片

在index view下，隨意點選一筆資料按下編輯，然後上傳圖片，確定能work。