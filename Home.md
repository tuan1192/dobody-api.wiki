# **Tài liệu API của dự án DOBODY**

**Update API**

|Ngày|Thay đổi|API|
| -------- | -------- | -------- |
|21/10/2015|Khởi tạo document|[all api](#)|
|22/10/2015|Thêm api math trade|[math trade api](http://git.dobody.net/tuannd/dobody-api/wikis/math-with-an-exchange)|
|22/10/2015|Cập nhật url api|[math trade api](#)|
|29/10/2015|Thêm api getlist notify|[get list notify](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-notify)|
|30/10/2015|Cập nhật các api notify|[notify](http://git.dobody.net/tuannd/dobody-api/wikis/home#5-notify)|
 
### **1. USER** 

#### **1.1. [OIDLOGIN: Đăng nhập bằng OpenID](http://git.dobody.net/tuannd/dobody-api/wikis/log-in-oid)**

#### **1.2. [GET USER INFO: Lấy thông tin cá nhân](http://git.dobody.net/tuannd/dobody-api/wikis/get-user-info)** 

#### **1.3. [UPDATE USER INFO: Chỉnh sửa thông tin cá nhân](http://git.dobody.net/tuannd/dobody-api/wikis/update-user-info)**

#### **1.4. [BLOCK USER: Khóa tài khoản](#) `closed`**

#### **1.5. [SIGN UP: Đăng ký thường](#) `closed`** 

#### **1.6. [VERIFY ACCOUNT: Xác minh tài khoản](#) `closed`** 

#### **1.7. [CHECK USER EXIST: kiểm tra tài khoản đã tồn tại hay chưa](http://git.dobody.net/tuannd/dobody-api/wikis/check-user-exist)** 

#### **1.8. [LOG OUT: Đăng xuất khỏi hệ thống](http://git.dobody.net/tuannd/dobody-api/wikis/log-out)** 

### **2. EXCHANGE** 

#### **2.1. [CREATE EXCHANGE: Tạo mới](http://git.dobody.net/tuannd/dobody-api/wikis/create-exchange)**

#### **2.2. [GET EXCHANGE DETAIL: Lấy thông tin chi tiết](http://git.dobody.net/tuannd/dobody-api/wikis/get-exchange-detail)**

#### **2.3. GET LIST EXCHANGE: Lấy danh sách**

#### **2.3.1. [GET LIST AROUND COMMON: Lấy danh sách exchange chung](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-exchange-around-common)**

#### **2.3.2. [GET LIST AROUND WITH USER: Lấy danh sách exchange phù hợp với user](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-exchange-around-map-with-user)**

#### **2.3.3. [GET LIST BY CATEGORY: Lấy danh sách exchange theo category](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-by-category)**

#### **2.3.4. [GET LIST BY USER: Lấy danh sách exchange theo user](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-exchange-by-user)**

#### **2.3.5. [GET LIST BY LIKED: Lấy danh sách exchange yêu thích](#) `updating`**

#### **2.4. [GET URL UPLOAD IMAGE: Upload ảnh](http://git.dobody.net/tuannd/dobody-api/wikis/upload-image-url)**

#### **2.5. [UPDATE LOCATION: Cập nhật vị trí](#) `sử dụng api UPDATE EXCHANGE`**

#### **2.6. [UPDATE EXCHANGE: Chỉnh sửa exchange](http://git.dobody.net/tuannd/dobody-api/wikis/update-exchange)**

#### **2.7. [REPORT EXCHANGE: Báo cáo một exchange](#) `updating`**

#### **2.8. [RATE EXCHANGE: Đánh giá một exchange](#) `updating`**

### **3. PREDICTION** 

#### **3.1. [GET LIST CATEGORY: Lấy danh mục](http://git.dobody.net/tuannd/dobody-api/wikis/get-all-categories)**

#### **3.2. [SEARCH CATEGORY NAME: Tìm kiếm tên danh mục](http://git.dobody.net/tuannd/dobody-api/wikis/predict-category-name)**

#### **3.3. [PREDICT PRODUCT NAME: Gợi ý tên sản phẩm](http://git.dobody.net/tuannd/dobody-api/wikis/predict-product-name)**

#### **3.4. [IP TO CITY: Lấy localtion theo IP client](http://git.dobody.net/tuannd/dobody-api/wikis/get-location-by-IP)**

#### **3.5. [GET TAG: Lấy thẻ đánh dấu dựa vào tên sản phẩm](http://git.dobody.net/tuannd/dobody-api/wikis/get-Content-From-String)**

### **4. MATH TRADE** 

#### **4.1. [MATH WITH AN EXCHANGE: Lấy danh sách EXCHANGE phù hợp](http://git.dobody.net/tuannd/dobody-api/wikis/math-with-an-exchange)**

### **5. NOTIFY** 

#### **5.1. [GET LIST NOTIFY: Lấy danh sách thông báo](http://git.dobody.net/tuannd/dobody-api/wikis/get-list-notify)**

#### **5.2. [SEND EXCHANGE INVITATION: Gửi lời mời đổi hàng](http://git.dobody.net/tuannd/dobody-api/wikis/send-exchange-invitation)**

#### **5.3. [ACCEPT EXCHANGE INVITATION: Chấp nhận lời mời đổi hàng](http://git.dobody.net/tuannd/dobody-api/wikis/accept-Invitation)**

### **6. ADMIN** 

#### **6.1. [VIEW REPORTED EXCHANGE: Xem danh sách exchange bị báo cáo](#) `updating`**

#### **6.2. [CLOSED AN EXCHANGE: Đóng các exchange vi phạm](#) `updating`**
