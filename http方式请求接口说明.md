机构端可根据自身需求采用http的方式请求接口，请依照下列步骤操作

### 1、所需数据材料
1. rsa公钥，请联系课栈网获取
2. 机构号merchant，课栈网提供
3. 加密签名字符串，课栈网提供
### 2、加密、拼装数据
```
array(
    'data' => 'xxxxxxxxxxxxx',//加密后的数据
    'timestamp' => '123123123123',//当前时间戳，精确到秒
    'merchant' => 'xxxxxx',//机构号
    'signature' => 'xxxxxxx',//签名
);
```
* data 依据具体接口（详见[Organize接口说明](https://github.com/kezhanwang/organize/wiki/Organize%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E)）所需的参数组装成数组，将该数组转化为json字符串得到str1，然后使用课栈网提供的公钥加密str1得到str2，之后base64转码str2得到str3，替换str3中的“+”为“%2B”得到最终结果。
* signature 将已经准备好的数组（即包含data，timestamp，merchant项的数组，不含signature）按key升序排序，之后用“|”连接各项的值拼接成字符串str1，str1后拼接“|”和加密签名字符串（课栈网提供）得到str2，之后使用SHA1加密str2得到最终结果（如果SHA1产生结果为原始2进制串，则需转化为16进制字符串）。
### 3、发起请求
* 方式：post
* 地址：（正式环境）http://pay.kezhanwang.cn/organize/service <br>
         （测试环境）http://open.pay.kezhanwang.cn/organize/service

将上一步骤所得的数组转化为json字符串，以后发起请求即可。
### 4、返回数据
返回数据为json格式字符串