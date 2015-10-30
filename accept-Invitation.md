#### ** API chấp nhận lời mời đổi hàng** 

**a) Mô tả chức năng API:**

* API sử dụng để chấp nhận lời mời đổi hàng.

**b) Request**

|METHOD|URL|
| -------- | -------- |
|POST|http://core.dobody.net/exchange/acceptInvitation|

|HEADER|VALUE|
| -------- | -------- |
|DOBODY6969|`tokenKey`|
|Content-Type|application/x-www-form-urlencoded|

**c) Parameter**

* Là chuỗi JSON bao gồm các Params sau: 

|Params|Type|Description|Example|
| -------- | -------- | -------- | -------- |
|emtId|`long`|Exchange match trade ID||

emtId: Chính là exchangeID đang gửi lời yêu cầu trao đổi.

* **Ví dụ:**  

`{"emtId": "5497896099167442"}` 
 
**d) Response**

* **Success:**

```javascript

```
* **Error:**

```javascript

```