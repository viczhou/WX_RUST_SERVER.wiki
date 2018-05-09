## VC点餐后台api

## 店铺版
   
## **1. 获取验证码** 
**请求路径:** https://viczhou.cn/应用地址/validate_code/getCode

**方法：POST**

**request:**

	{
	    'phone':'xxxxxx'
	}

**response:**

	{
	    'msg':0   (结果信息，0-success, 1-fail )
	}

**说明：**
code现在写死为123456，后面拿到接口再改。按道理这里只会success

## **2. 验证验证码**
**请求路径:** https://viczhou.cn/应用地址/validate_code/validate

**方法：POST**

**request:**

	{
	    'phone':'xxxxx',
	    'code':xxxxxx   (六位数字)
	}
**response:**
		
	{
	    'msg':0   (结果信息，0-success, 1-fail )
	}
**说明：**返回结果是否验证成功

## **3. 注册**

**方法：POST**

**请求路径:** https://viczhou.cn/应用地址/register/regist

request:

	{
	    'phone':'xxxxx',
	    'password':'xxxxxx'
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail )
	}
**说明：**返回结果是否注册成功

## **4. 登陆**
**请求路径:** https://viczhou.cn/应用地址/login/check

**方法：POST**

request:

	{
	    'phone':'xxxxx',
	    'password':'xxxxxx'
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail ，2-第一次登陆) ，
        'shop_id':xxxx,   //店铺id
        'user_id':xxx //用户id
	}
**说明：**刚注册的账户是没有店铺信息的，店铺id返回 -1 ，msg返回2 ,涉及数据库表：user _ shop,shop _ info.需要通过user _ id查询shop_id##

## **5. 上传图片**
**请求路径:** https://viczhou.cn/应用地址/shop/uploadImag

**方法：POST**

request:

	{
	    'filePath':'要上传文件资源的路径',
	    'file_name':'xxxxx',
        'flag': 0 (0-店铺头像 ， 1-菜品 )
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail)，
        'img_src':xxxxxxx
	}
**说明：**

## **6. 注册店铺**
**请求路径:** https://viczhou.cn/应用地址/shop/register

**方法：POST**

request:

	{
        'user_id : xxxxx,
	    'shop_name':'xxxxx',
	    'shop_phone':'xxxxxx',
        'shop_license':'00000000000000',
        'resp_name' : 'sssss'  //负责人姓名
        'resp_phone' : 'xxxxxxxxx',
        'shop_address' : 'xxxxxxxxx',
        'longitude' : '111111', //经度
        'latitude' : '11111' , //纬度
        'shop_img' : xxxxxxx
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail )，
        'shop_id' : xxxx
	}
**说明：**存入店铺信息，关于图片说明在跟目录建名为shop _ id文件夹，这里涉及的图片为店铺头像，命名为 shop _ img即可,后面会有桌码图片直接以数字命名。菜品图片命名规则不限制。图片上传完成后，再将图片路径更新到数据库表中，涉及数据库表名：shop _ info

## **7. 获取订单**
**请求路径:** https://viczhou.cn/应用地址/order/getShopOrderPage

**方法：POST**

request:

	{
	    'shop_id':'xxxxx',
		'limit':50, //分页条数，50条默认
        'page' :xx ，  //页码
        'desc' ： 0 // 0-未处理订单， 1 全部订单 ， 2-未结账订单
	}
response: JSONArray

	[{  
        'show':-1,   //这个直接传-1 ，就好了
        'table':xx , //桌号
        'price':xxxx,   //订单价格
        'time':xxx， //下单时间
        'order_id'：xxx, //订单号
        'status':xx  //订单状态
        'detail':[{
             'image':xxxx, //菜品图片
             'count':xxx ,   //数量
             'price':xxx ,   //价格
             'name':xxxxx   //菜名
        },{
             ...
        }]
	},
    {
        ...
    }]
**说明：**涉及表：shop _ order , order _ detail .show控制前台是否显示直接传-1就行了（前台拆分加字段太麻烦了）。关于参数desc,通过desc来表明获取的订单类型（即未处理还是全部订单等），后台通过desc控制sql查询条件就行了避免重复写接口，未处理订单筛选shop _ order中字段order _ status为0或2（即下单和申请退单的），全部订单则不筛选（根据时间倒序），未结账订单筛选值为3 

## **8. 更改登录密码**
**请求路径:** https://viczhou.cn/应用地址/login/change_pwd

**方法：POST**

request:

	{    
        'user_id':xxxxx ,
	    'old_password':'xxxxx' ,
	    'new_password':'xxxxxx'
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：**old_password正确则更新，否则返回1

## **9. 更改账号（手机号）**
**请求路径:** https://viczhou.cn/应用地址/login/chang_phone

**方法：POST**

request:

	{    
        'user_id':xxxxx ,
	    'new_phone':'xxxxx'
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：**不做旧账号校验，先验证验证码，成功后直接调用这个接口更新账号（手机号）

## **10. 更改店铺信息**
**请求路径:** https://viczhou.cn/应用地址/shop/change

**方法：POST**

request:

	{    
        'shop_id':xxxxx ,
	    'shop_name':'xxxxx',
	    'shop_phone':'xxxxxx',
        'resp_name' : 'sssss'  //负责人姓名
        'resp_phone' : 'xxxxxxxxx',
        'shop_address' : 'xxxxxxxxx',
        'longitude' : '111111', //经度
        'latitude' : '11111' , //纬度
        'shop_img' : xxxxxxx
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：**更新shop_info即可

## **11. 获取当日营业额即订单数**

**方法：POST**

**请求路径:** https://viczhou.cn/应用地址/order/getShopOrderCount

request:

	{
	    'shop_id':'xxxxx'
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail )
        'total_sales':xxxx , //今日营业额，不包括未结账的
        'order_count': xxxx //订单数
	}
**说明：**涉及数据库表：shop_order. 通过order _ time与order _ status筛选（order _ status === 3)，没有订单时营业额和订单返回0

## **12. 获取餐厅信息**
**请求路径:** https://viczhou.cn/应用地址/shop/getShopInfo

**方法：POST**

request:

	{    
        'shop_id':xxxxx 
	}
response:

	{   
        'msg': 0 , //0-success , 1-fail
	    'shop_name':'xxxxx',
	    'shop_phone':'xxxxxx',
        'shop_address' : 'xxxxxxxxx',
        'latitude':xxxxxx,
        'longitude':xxxxx,
        'shop_img' : 'xxxx' //店铺头像，图片name
        'shop_status':xxxx
	}
**说明：**msg一般是不会是1 ，后台查不到数据则返回msg=1 ,msg=1时其他字段不用返回，其他接口也是如此

## **13. 添加菜单（左侧一级分类）**
**请求路径:** https://viczhou.cn/应用地址/shop_menu/add

**方法：POST**

request:

	{    
        'shop_id':xxxxx ,
	    'menu_content':'xxxxx' //菜单名
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'menu_id':xxxx //该分类的id
	}
**说明：** shop_menu表增加记录即可

## **14. 删除菜单（左侧一级分类）**
**请求路径:** https://viczhou.cn/应用地址/shop_menu/delete

**方法：POST**

request:

	{    
        'menu_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：** 把改菜单下的菜品级联删除掉

## **15. 查询菜单（左侧一级分类）**
**请求路径:** https://viczhou.cn/应用地址/shop_menu/getMenu

**方法：POST**

request:

	{    
        'shop_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'menu' : [{
             'menu_id':xxxx , //菜单分类id
             'menu_name':xxxx
        },
        {
             ...
        }]
	}
**说明：** 根据shop_id查菜单名

## **16. 查询菜品**
**请求路径:** https://viczhou.cn/应用地址/food/getFood

**方法：POST**

request:

	{    
        'menu_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'data' : [{
            'id':xxxxx ,
            'food_name':xxxxx ,
            'food_price':xxxxx,
            'food_img':xxx
        },
        {
            ...
        }]
	}
**说明：** 

## **17. 更新菜品**    
**请求路径:** https://viczhou.cn/应用地址/food/update

**方法：POST**

request:

	{    
        'food_id':xxxxx ,
		'menu_id':xxxxxx,
        'food_name':xxxxx ,
        'food_price':xxxxx,
        'food_img':xxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：**根据food_id更新即可

## **18. 删除菜品**
**请求路径:** https://viczhou.cn/应用地址/food/delete

**方法：POST**

request:

	{    
        'food_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：**根据food_id删除即可

## **18. 添加菜品** 
**请求路径:** https://viczhou.cn/vc_rest/food/add

**方法：POST**

request:

	{    
        'menu_id':xxxxx ,
        'food_img':xxxxx,
        'food_name':xxxxx,
        'food_price':xxxxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'food_id':xxxxx
	}
**说明：**

## **19. 添加桌面码**
**请求路径:** https://viczhou.cn/

**方法：POST**

request:

	{    
        'table_id':xxxx , //桌号，生成二维码时作为参数post进去 
        'page' : xxxxxx   //传给微信api的小程序页面地址  api中path参数
        'scene':xxxx //参数
	}
response:

	{
	    'msg':0 ,  (结果信息，0-success, 1-fail) 
        'img_url':xxxxxx //图片地址
	}

**说明：**生成用户版带桌号的小程序码，生成后将二维码图片存入店铺的文件夹，以桌号命名图片，后台先校验table _ id是否已存在二维码图片，已存在则返回 msg=1,img _ url不用返回。

## **20. 通过订单号查询订单详情**
**请求路径:** https://viczhou.cn/应用地址/order/getOrderDetail

**方法：POST**

request:

	{    
        'order_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'order_price':xxxx ,
        'order_satus':xxx ,
        'order_time':xxx ,
        'order_detail':[{
             'food_count':xxxxx ,
             'food_price':xxxxx,
             'food_name':xxxx
        },
        {
             ...
        }]
	}
**说明：**

## **21. 扫码结束订单**
**请求路径:** https://viczhou.cn/应用地址/order/pay

**方法：POST**

request:

	{    
        'order_id':xxxxx 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：** 店铺版扫描用户版二维码结账，获取信息后确认结账改变订单状态，涉及数据库：shop _ order,将对应的订单状态改为已完成（order _ status = 3）即可

## **22. 更改营业状态**
**请求路径:** https://viczhou.cn/应用地址/shop/changeStatus

**方法：POST**

request:

	{    
        'shop_id':xxxxx,
        'status': 0  // 0-营业  1-打烊 
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
	}
**说明：** 涉及数据库shop_info   更新shop_status字段即可

## **23. 查询营业状态**
**请求路径:** https://viczhou.cn/
**方法：POST**

request:

	{    
        'shop_id':xxxxx,
       
	}
response:

	{
	    'msg':0   (结果信息，0-success, 1-fail) ，
        'status': 0  // 0-营业  1-打烊 
	}
**说明：** 涉及数据库shop_info   



## VC用户版后台api

## 用户版
   
## **1. 下单** 
**请求路径:** https://viczhou.cn/

**方法：POST**

**request:**

	{
	    'shop_id':'xxxxxx',
        'table':'xxxxx',
        'detail':[{
             'image':xxxx, //菜品图片
             'count':xxx ,   //数量
             'price':xxx ,   //价格
             'name':xxxxx   //菜名
        },{
             ...
        }]
	}

**response:**

	{
	    'msg':0   (结果信息，0-success, 1-fail )，
        'order_status':'xxxxxx',
        'order_id':'xxxxxxxx'
	}

**说明：**
订单时间拿服务器时间，

## **2. 保存用户信息**
**请求路径:** https://viczhou.cn/

**方法：POST**

**request:**

	{
	    'open_id':'xxxxx'
	}
**response:**
		
	{
	    'msg':0   (结果信息，0-success, 1-fail ),
        'user_id':'xxxxx'
	}
**说明：**  失败时 user_id不用返回，或者返回-1   

## **3. 查询用户信息**
**请求路径:** https://viczhou.cn

**方法：POST**

**request:**

	{
	    'open_id':'xxxxx'
	}
**response:**
		
	{
	    'msg':0   (结果信息，0-success, 1-fail )，
        'user_id':'xxxxx'
	}
**说明：**

## **4. 根据用户查询订单**
**请求路径:** https://viczhou.cn

**方法：POST**

**request:**

	{
	    'user_id':'xxxxx',
        'limit':50, //分页条数，50条默认
        'page' :xx ，  //页码
	}
**response:**
		
	[{  
        'show':-1,   //这个直接传-1 ，就好了
        'shop_name':'xxxxxxxx',
        'table':xx , //桌号
        'price':xxxx,   //订单价格
        'time':xxx， //下单时间
        'order_id'：xxx, //订单号
        'status':xx  //订单状态
        'detail':[{
             'image':xxxx, //菜品图片
             'count':xxx ,   //数量
             'price':xxx ,   //价格
             'name':xxxxx   //菜名
        },{
             ...
        }]
	},
    {
        ...
    }]
**说明：**   **这个接口先空着  不写 **  

## **5. 消息**
**请求路径:** https://viczhou.cn

**方法：POST**

**request:**

	{
	    'msg':'xxxxx'，
        'table':'xxxxx'
	}
**response:**
		
	{
	    'msg':0   (结果信息，0-success, 1-fail )，
	} 
**说明：**  直接将msg和table原样推送出去就行了 ,不需要操作数据库


## **6. ** 通过登录凭证查询用户openid
**请求路径:** https://viczhou.cn/vc_rest/utils/openId

**方法：POST**

request:

	{    
        'js_code':xxxxx 
	}
response:

	{
	    'session_key':xxxxxxxx ,
        'openid':xxxxxxx
        
	}
**说明：**  