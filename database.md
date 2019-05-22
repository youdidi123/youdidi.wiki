# 1、User表
* id , int , 主键 , 自增 , notnull
* nickname , varchar : 微信名
* sex , tinvInt : 性别，从微信获取，1:男性 2:女性 0:未知
* city , varchar : 所在城市，微信获取，utf8
* country , varchar : 所在国家，微信获取 ,utf8
* province , varchar : 省份， 微信获取，uf8
* subscribe_time ,  varchar : 关注公众号时间，unix时间戳
* unionid , varchar, 唯一ID，跨公众号时使用
* subscribe , tinvInt : 是否关注公众号，0:是 1:不是
* passwd , varchar : 密码，接入微信后不使用，目前存储的是明文
* openId , varChar(255) : 关联微信用户的ID，后续接入微信后这个字段做为主键(对当前公众号唯一)
* wechatImg , varChar : 微信用户头像存储路径
* phone , varChar : 用户手机号
* isPhoneVer , tinvInt : 手机号是否以绑定，0:未绑定 1:已绑定
* isDriver , tinvInt : 是否是验证的司机，0:未验证 1:验证中 2:以验证 3:验证未通过
* sfzNum , varchar : 身份证号
* sfzImg , varchar : 身份照片地址
* orderNumWV , tinvInt : 未验证的情况下，做为司机完成了多少单子（未验证仅能发一单，单子里需标注未进行过司机验证）
* isVer , tinvInt : 是否进行了实名验证，0:未验证 1:验证中 2:以验证 3:验证未通过 （保留字段，当前系统不强制实名验证）
* realName , varchar utf8 : 用户真实姓名，当前系统仅有验证的司机会录入真实姓名
* isStaff , tinvInt : 是否为油田员工，0:未验证 1:验证中 2:以验证 3:验证未通过（保留字段，当前系统不验证）
* onRoadType , tinvInt: 当前是否在行程中，0:未在行程中 1:做为乘客在行程中 2:做为司机在行程中
* orderNumAsP , int , 做为司机总共有多少但（包括刚创建，行程中，完成，取消的所有单）
* orderNumAsD , int , 做为乘客总共有多少但（包括刚创建，行程中，完成，取消的所有单）
* starAsP , int , 做为司机总共获取过多少星星
* starAsD , int , 做为乘客总共获取过多少星星
* balance ， float , 用户账户余额
* isVip , tinvInt: 0:不是会员 1:是会员 2:会员过期 （当前暂不引入会员逻辑）
* vipDate , varchar : 会员到期日志的unix时间戳 (当前暂时不引入)

