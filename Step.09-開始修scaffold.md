### \_form

fix `app/views/dashboard/admin/items/_form.html.erb`，只留下
```html
<div class="actions">
  <%= f.submit %>
</div>
```
### edit

fix `app/views/dashboard/admin/items/edit.html.erb`

完整code
```html
<h1>Editing Item</h1>

<%= form_for @item, dashboard_admin_item_path, method: :patch  do |f| %>
  <%= render 'form' %>
<% end %>

<%= link_to 'Show', @item %> |
<%= link_to 'Back', items_path %>
```

先改成這樣，但是他的route是錯的
```html
<h1>Editing Item</h1>

<%= form_for @item  do |f| %>
  <%= render 'form' %>
<% end %>

<%= link_to 'Show', @item %> |
<%= link_to 'Back', items_path %>
```

我們`rake routes`，一樣看`Controller#Action`
```
dashboard_admin_items GET    /dashboard/admin/items(.:format)             dashboard/admin/items#index
                      POST   /dashboard/admin/items(.:format)             dashboard/admin/items#create
new_dashboard_admin_item GET    /dashboard/admin/items/new(.:format)         dashboard/admin/items#new
edit_dashboard_admin_item GET    /dashboard/admin/items/:id/edit(.:format)    dashboard/admin/items#edit
 dashboard_admin_item GET    /dashboard/admin/items/:id(.:format)         dashboard/admin/items#show
                      PATCH  /dashboard/admin/items/:id(.:format)         dashboard/admin/items#update
                      PUT    /dashboard/admin/items/:id(.:format)         dashboard/admin/items#update
                      DELETE /dashboard/admin/items/:id(.:format)         dashboard/admin/items#destroy
```

我們在edit頁面，送出表單後會透過HTML動詞`Patch`來update資料，所以我們要找`dashboard/admin/items#update`。我們會看到update沒有`Prefix`可以用，我們就找他的上面一個，也就是`dashboard_admin_item`因為查看`URI Pattern`他們都是在同一層，就能把`form_for`改成
```
<%= form_for @item, dashboard_admin_item_path, method: :patch  do |f| %>
```

### new

fix `app/views/dashboard/admin/items/new.html.erb`

完整code
```html
<h1>New Item</h1>

<%= form_for @item, dashboard_admin_items_path, method: :post  do |f| %>
  名稱： <%= f.text_field :name %><br>
  價格： <%= f.number_field :price %>
  <button type="submit" >送出</button>
<% end %>
```

我們一樣是要先看route，我們現在在`new.html.erb`按下submit後會透過HTML動詞`POST`來**create**一筆資料，所以我們要找`dashboard/admin/items#create`。找到後發現沒有`Prefix`，所以找上面一個，找到`dashboard_admin_items`

JC在此手刻了表單內容。

由於原本用scaffold生成的`link_to "Back"`他的路由是錯的，所以就先砍掉。

### fix edit

fix `app/views/dashboard/admin/items/edit.html.erb`
```html
<h1>Editing Item</h1>

<%= form_for @item, dashboard_admin_item_path, method: :patch  do |f| %>
  名稱： <%= f.text_field :name %><br>
  價格： <%= f.number_field :price %>
  <button type="submit" >送出</button>
<% end %>
```
由於`link_to 'Show'`、`link_to 'Back'`都是錯的，所以砍掉，表單內容改成先前手刻的

由於都沒用到`_form.html.erb`所以我們就去把他砍掉

delete `app/views/dashboard/admin/items/_form.html.erb`

### fix index

fix `app/views/dashboard/admin/items/index.html.erb`
改成
```html
<p id="notice"><%= notice %></p>

<h1>產品列表</h1>

<table>
  <thead>
    <tr>
      <th>id</th>
      <th>名稱</th>
      <th>價格</th>
      <th>管理</th>
    </tr>
  </thead>

  <tbody>
    <% @items.each do |item| %>
      <tr>
        <td><%= item.id %></td>
        <td><%= item.name %></td>
        <td><%= item.price %></td>
        <td>
          <%= link_to '編輯', edit_item_path(item) %>
          <%= link_to '刪除', item, method: :delete, data: { confirm: '你確定嗎?' } %>
        </td>
      </tr>
    <% end %>
  </tbody>
</table>

<br>

<%= link_to 'New Item', new_dashboard_admin_item_path %>
```

最後面的`<%= link_to 'New Item', new_item_path %>`他的路由也是錯的，由於我們要建立一個新的item，所以我們`rake routes`去找`dashboard/admin/items#new`相對應的Prefix，也就是`new_dashboard_admin_item`而他是透過Html Verb `Get`，由於這邊是由scaffold生成的，所以我們可以不用給HTML Verb

### 建立dashboard與admin的layout

我們透過在iTerm下指令的方式複製`application.html.erb`然後再去改它
```
jccart/app/views/layouts

ls
>>  application.html.erb

cp application.html.erb dashboard.html.erb
cp application.html.erb admin.html.erb

ls
>> admin.html.erb		application.html.erb	dashboard.html.erb
```

### fix application.html.erb

fix `app/views/layouts/application.html.erb`
```html
<body>

<h1>對外頁面:public</h1>

<% if current_user %>

  ...
  ...
  ...
</body>  
```

這麼做的好處是，美工就能對這頁做美化

### fix dashboard.html.erb

fix `app/views/layouts/dashboard.html.erb`

完整code
```html
<!DOCTYPE html>
<html>
<head>
  <title>JCcart</title>
  <%= stylesheet_link_tag    'application', media: 'all' %>
  <%= javascript_include_tag 'application' %>
  <%= csrf_meta_tags %>
</head>
<body>

<h1>使用者後台: dashboard</h1>

Hi! <%= current_user.email %>, <%= link_to "登出", destroy_user_session_path, method: "delete" %>

<%= will_paginate @paginate if @paginate %>

<hr>

<%= yield %>

<hr>

<%= will_paginate @paginate if @paginate %>
</body>
</html>

```
由於我們強制要登入，所以一定會有`current_user`可以用，所以delete `current_user判斷式`

### fix admin.html.erb

fix `app/views/layouts/admin.html.erb`

```rb
<!DOCTYPE html>
<html>
<head>
  <title>JCcart</title>
  <%= stylesheet_link_tag    'application', media: 'all' %>
  <%= javascript_include_tag 'application' %>
  <%= csrf_meta_tags %>
</head>
<body>

<h1>後台頁面：admin</h1>

Hi! <%= current_manager.email %>, <%= link_to "登出", destroy_manager_session_path, method: "delete" %>

<hr>

<ul>
  <li><%= link_to "商品管理", dashboard_admin_items_path %></li>
</ul>

<%= will_paginate @paginate if @paginate %>

<hr>

<%= yield %>

<hr>

<%= will_paginate @paginate if @paginate %>
</body>
</html>
```

要注意：我們現在用的是管理者，所以路由要從`user`改成`manager`，`current_user`要改成`current_manager`

再來是`link_to "商品管理"`。我們要先看到`全部商品`，然後才能做編輯。為了要先看到全部商品，所以我們要去找i`items#index`，所以我們要去路由找`dashboard/admin/items#index`，他的Prefix是`dashboard_admin_items`，這邊一樣是由scaffold生成的，所以不用給HTML Verb  

### 測試剛剛打的頁面是否都能work

##### 頁面：`localhost:3000`

去`localhost:3000`測試，需要先`rake db:migrate`，然後發現噴了。這是由於scaffold又幫我們建了`20160907072602_create_items.rb`與`20160907073156_create_cates.rb`，但是我們先前已經見過這兩個table了，所以我們下指令刪除它
```
jccart db/migrate

rm 20160907072602_create_items.rb
rm 20160907073156_create_cates.rb
```

然後我們再重整`localhost:3000`的頁面，就能順利work了。

##### 頁面：`localhost:3000/dashboard/admin/items`

測試時`localhost:3000/dashboard/admin/items`，會發現我們被轉到`localhost:3000/managers/sign_in`，要我們登入manager

我們剛剛manager的帳號密碼

>帳號：wer@wer.wer
>密碼：werwerwer

進去後會發現，我們controller沒有打

### fix admin/items_controller

fix `app/controllers/dashboard/admin/items_controller.rb`

```rb
class Dashboard::Admin::ItemsController < Dashboard::Admin::AdminController
  def index
    @items = @paginate = Item.paginate(:page => params[:page])
  end
end
```

然後重整頁面，就能順利進入`localhost:3000/dashboard/admin/items`

### fix admin_controller.rb

成功後會發現`h1`tag寫得是`對外頁面：public`，是因為我們少一個語句在controller內

fix `app/controllers/dashboard/admin/admin_controller.rb`
```rb
class Dashboard::Admin::AdminController < ApplicationController
  before_action :authenticate_manager!
  layout 'admin'
end
```

當我們在` Dashboard::Admin::AdminController`寫上`layout 'admin'`後，所有繼承他的controller，自動變成後台的頁面。