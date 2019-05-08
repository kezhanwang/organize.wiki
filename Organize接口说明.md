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
     *               'status' => '1',  //改账期状态
     *               'bill_date' => '201709',  //账期
     *               'installment_plan' => '1',  //当前期数
     *               'installment' => '24',  //总期数
     *               'principal' => '100.00',  //本期应还本金，单位：元
     *               'interest' => '10.00',  //本期应还服务费，单位：元
     *               'overdue_days' => '10',    //本期逾期天数
     *               'overdue_fees' => '30.00',  //本期应还逾期手续费，单位：元
     *               'overdue_fine_interest' => '1.00',  //订本期应还逾期罚息，单位：元
     *               'total' => '1141.00',  //本期应还总额
     *               'should_repay_date' => '2017-09-15',  //本期应还时间
     *               'miss_principal' => '100.00',  //本期未还本金，单位：元
     *               'miss_interest' => '10.00',  //本期未还服务费，单位：元
     *               'miss_overdue_fees' => '30.00',  //本期未还逾期手续费，单位：元
     *               'miss_overdue_fine_interest' => '1。00',  //本期未还逾期罚息，单位：元
     *               'miss_total' => '141.00',  //本期未还总额，单位：元
     *               'repay_principal' => '0.00',  //本期已还本金，单位：元
     *               'repay_interest' => '0.00',  //本期已还服务费，单位：元
     *               'repay_overdue_fees' => '0.00',  //本期已还逾期手续费，单位：元
     *               'repay_overdue_fine_interest' => '0.00',  //本期已还逾期罚息，单位：元
     *               'repay_total' => '0.00',  //本期已还总额，单位：元
     *           ),
     *           array(),
     *           ……
     *       ),
     *   ),
     *  );
    */
```
### 3、ORG10003
>该接口用于机构端根据身份证号查询某一学员所有订单的基本信息及当前状态
请求数据
```php
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10003',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'idcard' => 'xxxxxxx',  //身份证号码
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
     *   'data' => [
     *       {
     *          "idcard_name": "张三",//姓名
     *          "idcard": "xxxxxxxxx",//身份证号码
     *          "phone": "18612341234",//电话号码
     *          "bank_id": "105",//银行id
     *          "bank_name": "中国建设银行"//银行名称
     *          "bank_account": "6217003380012345678",//银行卡号
     *          "lid": "123456",//订单id
     *          "money_apply": "6960.00",//申请金额
     *          "money_school": "6396.24",//机构收款金额
     *          "status": "100",//状态
     *          "status_desp": "学员还款中",//订单状态描述
     *          "class": "123",//班级名称
     *          "loan_product": "KZTX-12",//金融产品
     *          "contract_order": "xxxxxxxxxxxx",//合同编号
     *          "ctime": "2018-08-21 21:35:40",//订单创建时间
     *          "pass_time": "2018-08-21 21:35:40",//订单审核通过时间
     *          "pay_time": "2018-08-21 21:35:40",//订单放款时间
     *          "cid": "1001234",//课程id
     *          "course_name": "xxxx精英级",//课程名称
     *          "sid": "12345",//分支机构id
     *          "branch_name": "xxxx教育（xxxx校区）",//分支机构名称
     *          "sbid": "23456",//总校id
     *          "school_name": "xxxx教育培训有限公司",//总校名称
     *      },
     *      ……
     *    ]
     *  );
     */
```
### 4、ORG10004
>该接口用于机构管理员操作机构审核
请求数据
```php
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10004',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'lid' => '123456',  //订单id
        'type' => '2',  //操作：1：审核通过，2：审核拒绝
        'adviser' => 'xxxxx', //（可选）课程顾问，操作为1时必填
        'remark' => 'xxxxx',  //（可选）拒绝原因，操作为2时必填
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
     *   'data' => {},
     *  );
     */
```
### 5、ORG10005
>该接口用于机构管理员操作上课确认
请求数据
```php
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10005',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'lid' => '123456',  //订单id
        'type' => '2',  //操作：1：确认上课，2：取消上课
        'remark' => 'xxxxx',  //（可选）取消原因，操作为2时必填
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
     *   'data' => {},
     *  );
     */
```
### 6、ORG10006
>该接口用于机构端按更新日期获取分期列表 
请求数据
```php
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10006',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'date' => '2018-xx-xx',  //日期，默认为当天
        'page' => '1',  //页码，最小值为1
        'pageSize' => '10',  //每页数据量，默认值为10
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
     *              "idcard_name": "张三",//姓名
     *              "idcard": "xxxxxxxxx",//身份证号码
     *              "phone": "18612341234",//电话号码
     *              "bank_id": "105",//银行id
     *              "bank_name": "中国建设银行"//银行名称
     *              "bank_account": "6217003380012345678",//银行卡号
     *              "lid": "123456",//订单id
     *              "money_apply": "6960.00",//申请金额
     *              "money_school": "6396.24",//机构收款金额
     *              "status": "100",//状态
     *              "status_desp": "学员还款中",//订单状态描述
     *              "class": "123",//班级名称
     *              "loan_product": "KZTX-12",//金融产品
     *              "contract_order": "xxxxxxxxxxxx",//合同编号
     *              "ctime": "2018-08-21 21:35:40",//订单创建时间
     *              "pass_time": "2018-08-21 21:35:40",//订单审核通过时间
     *              "pay_time": "2018-08-21 21:35:40",//订单放款时间
     *              "cid": "1001234",//课程id
     *              "course_name": "xxxx精英级",//课程名称
     *              "sid": "12345",//分支机构id
     *              "branch_name": "xxxx教育（xxxx校区）",//分支机构名称
     *              "sbid": "23456",//总校id
     *              "school_name": "xxxx教育培训有限公司",//总校名称
     *           ),
     *           array(),
     *           ……
     *       ),
     *       'page' => '1',  //当前页数
     *       'pageSize' => '10',  //当前分页大小
     *       'total' => '100',  //总分期订单数量
     *   ),
     *  );
    */
```
### 7、ORG10007
>该接口用于机构端新加用户 
请求数据
```php
    use Organize\Client as Organize;
    ...
    ...
    $data = array(
        'api' => 'ORG10007',  //API关键词存在于src/Organize/Config.php 中
        'version' => '1.0.0',  //版本号存在于src/Organize/Config.php 中
        'child_merchant' => 'xxxx',  //机构号，由课栈统一提供
        'phone' => '18812341234',  //手机号码（必填）
        'name' => 'xxx',  //真实姓名（必填）
        'work_type' => '1',  //工作状态,1在职,2学生,3待业（可选）
        'home_address' => 'xxxxxxxxxx',  //家庭住址（可选）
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
     *   'data' => {},
     *   ....
     *  );
    */
```