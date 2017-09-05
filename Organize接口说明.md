## API接口列表
### 1、ORG10001
>该接口用于机构端对接课栈网金融中心，获取该机构旗下的分期业务数据
请求数据
```php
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
返回结果
```php
    /**
     * 返回的$client中$client['body']为json格式
    */
    $result = json_decode($client['body'], true);
    /**
     * $result = array(
     *   'code' => 0, //业务状态码，0为成功，其余为失败状态码
     *   'msg' => 'success', //消息，状态码为0为success，否则各类异常错误信息
     *   'data' => array(
     *       'lists' => array(
     *           array(
     *               'lid' => 'xxxx',  //分期订单号
     *               'money_apply' => 'xxxx.xx',  //分期申请金额，单位：元
     *               'ctime' => 'xxxx-xx-xx xx:xx:xx',  //申请时间，YYYY-mm-dd HH:ii:ss
     *               'pay_time' => 'xxxx-xx-xx xx:xx:xx',  //放款时间，YYYY-mm-dd HH:ii:ss ，未放款时为空
     *               'money_school' => 'xxx.xx',  //机构应收金额，单位：元
     *               'idcard_name' => '张三',  //姓名
     *               'phone' => '15101010000',  //分期申请时手机号
     *               'bank_account' => '6224xxxxxxx',    //银行卡号
     *               'class' => '1',  //班级
     *               'remark' => 'xxxxx',  //订单备注信息
     *               'cname' => 'IOS',  //分期课程
     *               'status' => '审核中',  //订单状态
     *           ),
     *           array(),
     *           ……
     *       ),
     *       'total' => '100',  //总分期订单数量
     *   ),
     *  );
    */
```
### 2、ORG10002
>该接口用户机构端获取某一分期订单的还款计划表
请求数据
```php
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
返回结果
```php
    /**
     * 返回的$client中$client['body']为json格式
    */
    $result = json_decode($client['body'], true);
    /**
     * $result = array(
     *   'code' => 0, //业务状态码，0为成功，其余为失败状态码
     *   'msg' => 'success', //消息，状态码为0为success，否则各类异常错误信息
     *   'data' => array(
     *       'bill' => array(
     *           array(
     *               'lid' => 'xxxx',  //分期订单号
     *               'status' => '1',  //分期申请金额，单位：元
     *               'bill_date' => 'xxxx-xx-xx xx:xx:xx',  //申请时间，YYYY-mm-dd HH:ii:ss
     *               'installment_plan' => 'xxxx-xx-xx xx:xx:xx',  //放款时间，YYYY-mm-dd HH:ii:ss ，未放款时为空
     *               'installment' => 'xxx.xx',  //机构应收金额，单位：元
     *               'principal' => '张三',  //姓名
     *               'interest' => '15101010000',  //分期申请时手机号
     *               'overdue_days' => '6224xxxxxxx',    //银行卡号
     *               'overdue_fees' => '1',  //班级
     *               'overdue_fine_interest' => 'xxxxx',  //订单备注信息
     *               'total' => 'IOS',  //分期课程
     *               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
*               'should_repay_date' => '审核中',  //订单状态
     *           ),
     *           array(),
     *           ……
     *       ),
     *   ),
     *  );
    */
```