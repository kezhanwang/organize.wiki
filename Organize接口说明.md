#Organize接口说明
## API接口列表
### 1、ORG10001
>该接口用于机构端对接课栈网金融中心，获取该机构旗下的分期业务数据
data 参数说明
```php
    $data = array(
        'api' => 'ORG10001',
        'version' => '1.0.0',
        'child_merchant' => '机构号，由课栈统一提供',
        'page' => '1',  //页码，最小值为1
        'pageSize' => '10',  //每页数据量，默认值为10，最大值为20
    );
