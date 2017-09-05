#Organize接口说明
## API接口列表
### 1、ORG10001
>该接口用于机构端对接课栈网金融中心，获取该机构旗下的分期业务数据
```php 请求
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10001',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'page' => '1',  //页码，最小值为1
        'pageSize' => '10',  //每页数据量，默认值为10，最大值为20
    );
    $client = new Organize($merchant, $signature, $data, $rsaPublicFile);
    ...
    ...
```
### 2、ORG10002
>该接口用户机构端获取某一分期订单的还款计划表
```php 请求
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10001',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'lid' => 'xxxxx',  //订单号，由接口ORG10001返回的结果中提供
    );
    $client = new Organize($merchant, $signature, $data, $rsaPublicFile);
    ...
    ...
```