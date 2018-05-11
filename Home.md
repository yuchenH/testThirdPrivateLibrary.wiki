# 预测首页信息

/analysis/predictIndex

请求参数说明

| 参数名称 | 参数类型 | 参数描述 | 必要字断 | 字断说明 |
| :--- | :--- | :--- | :--- | :--- |
| gameEn | String | 彩种名称 | 是 | ssq:双色球 |
| deviceId | String | 设备唯一标识 | 是 | |
| token | String | token | 否 | |



返回参数说明

| 参数名称 | 参数类型 | 参数描述 | 说明 |
| :--- | :--- | :--- | :--- |
| historyInfo | Map | 历史预测信息（见下） | |
| currentPeriodId | String | 当前期次ID | |
| showMsg | String | 剩余次数文案 | |
| leftCount | int | 剩余次数 | |
| predictBehandBtnMsg | String | 预测按钮下面信息 | |
| adInfo | String | 预测按钮上面文案信息 | |
| leadLoginFlag | String | 引导登录标识 0:不引导 1引导 | |

返回参数historyInfo说明

| 参数名称 | 参数类型 | 参数描述 | 说明 |
| :--- | :--- | :--- | :--- |
| lastPeriodWinNum | String | 上一期开奖号码 | |
| lastPeriodId | String | 上一期id | |
| cumulateWinMoney | String | 累计中奖金额 | |
| awardLevelInfo | Integer \[ \] | 预测中奖等级详情 | ｛一等奖个数，二等奖个数，三等奖个数｝ |

## Example


```
{
    "msg":"success",
    "code":0,
    "data":{
        "predictWinNum":"",
        "redKillThreeAd":"最高10连中",
        "predictBehandBtnMsg":"点击“智慧”获取预测号码",
        "socialAd":"高手在这里",
        "leftCount":3,
        "historyInfo":{
            "lastPeriodWinNum":"06 09 10 14 28 30:05",
            "lastPeriodId":"2018020",
            "cumulateWinMoney":"69094614",
            "awardLevelInfo":[
                3,
                89,
                581
            ],
            "lastPeriodWinNumOpenText":""
        },
        "redTwentyAd":"近期中6红",
        "blueKillThreeAd":"最高12连中",
        "currentPeriodId":"2018021",
        "adInfo":"每期科学预测10000注，点智慧获取",
        "showMsg":"共*3#次",
        "predictSorts":[
            {
                "rightImg":"",
                "titleImg":"https://ohduoklem.qnssl.com/%E7%BA%A2%E7%90%8320@3x.png",
                "sortName":"red20",
                "predictName":"红球围20码",
                "predictAd":"近期中6红"
            },
            {
                "rightImg":"",
                "titleImg":"https://ohduoklem.qnssl.com/%E7%BA%A2%E7%90%83%E6%9D%803@3x.png",
                "sortName":"redKill3",
                "predictName":"红球杀3码",
                "predictAd":"最高12连中"
            },
            {
                "rightImg":"",
                "titleImg":"https://ohduoklem.qnssl.com/%E7%AF%AE%E7%90%83%E6%9D%803@3x.png",
                "sortName":"blueKill3",
                "predictName":"蓝球杀3码",
                "predictAd":"最高12连中"
            }
        ],
        "leadLoginFlag":0
    },
    "serverTime":"2018-02-24 19:44:58"
}
```