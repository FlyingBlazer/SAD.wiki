Information Interchange Specifications (IIS)
===

## index

选择省份，链接到地址`/choose-location/beijing`（将`beijing`替换为省份名称）。

查看所有医院，链接到地址`/hospitals`即可（系统会自动识别并只显示用户所选省份的医院）。

搜索，提交到地址`/search/搜索文字`即可。

## hospital_list

医院链接到地址`/concierge/reserve/:hospital_id`（将`:hospital_id`替换为医院 ID）。

该页面可用参数说明如下：

### search

```
true
```

或者

```
false
```

### searchText

若`search`为true，则为具体搜索文字。

### province

若`search`为false，则为具体省份。

### username

```
username
```
### list 

source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 2-1-1

```
[
  {
    "id": 1,
    "name": "协和医院",
    "level": "三级甲等",
    "province": "北京",
    "city": "北京",
    "address": "xxxx",
    "telephone": "xxxx",
    "website": "www.google.com",
    "description": "这是一家好医院"
  },
  {
    "id": 2,
    "name": "昌平医院",
    "level": "三级甲等",
    "province": "北京",
    "city": "北京",
    "address": "xxxx",
    "telephone": "xxxx",
    "website": "www.google.com",
    "description": "这是一家好医院"
  }
]
```
## hospital

用户选择科室和医生，链接到地址`/concierge/reserve/:hospital_id/:department_id/:expert_id`。

该页面可用参数说明如下：

### username
```
username
```
### detail
source: SAD-API 2-1-2

```
{
  "errcode": 0,
  "errmsg": "success",
  "id": 1,
  "name": "协和医院",
  "level": "三级甲等",
  "province": "北京",
  "city": "北京",
  "address": "xxxx",
  "telephone": "xxxx",
  "website": "www.google.com",
  "description": "这是一家好医院"
}
```
### departments
source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 2-3-1

```
[
  {
    "id": 1,
    "name": "xxx",
    "phone": "838141",
    "description": "xxxxxx"
  },
  {
    "id": 2,
    "name": "xxx",
    "phone": "838143",
    "description": "xxxxxx"
  }
]
```
### doctors
source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 2-2-1

```
{
  "1": [
    {
      "id": 2,
      "name": "李四",
      "hospital": "协和医院",
      "department": "口腔科",
      "title": "副主任医师",
      "description": "擅长治疗xxx",
      "photo_url": "http://www.example.com/383d1adc.png"
    },
    {
      "id": 3,
      "name": "李四",
      "hospital": "协和医院",
      "department": "口腔科",
      "title": "副主任医师",
      "description": "擅长治疗xxx",
      "photo_url": "http://www.example.com/383d1adc.png"
    }
  ],
  "2": []
}
```

其中`"1"`，`"2"`为科室 ID。

## doctor

用户选择时间，之后将如下数据以 POST 方式发送到地址`/concierge/reserve/confirm`：

- `hospital`（医院名称）
- `hispitalId`（医院 ID）
- `department`（科室名称）
- `departmentId`（科室 ID）
- `doctor`（医生名称）
- `doctorId`（医生 ID）
- `resvDate`（预约日期，格式为`yymmdd`）
- `resvTime`（预约时间，可为`morning`、`afternoon`或者`evening`）
- `title`（医生职称）
- `price`（挂号费）
- `day`（预约时间，星期几，例如`星期三`）

POST 数据的格式必须为`x-www-form-urlencoded`，注意，不能为`form-data`或`raw`。

该页面可用参数说明如下：

### username
```
username
```

### hospitalId
```
1
```


### departmentId
```
1
```

### detail
source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 2-2-5

```
{
  "id": 1,
  "name": "张三",
  "hospital": "协和医院",
  "department": "口腔科",
  "title": "副主任医师",
  "description": "擅长治疗xxx",
  "photo_id": "fa7f282d1a52ddc",
  "price": 288,
  "time_slots": [
    {
      "date": {
        "year": 2014,
        "month": 12,
        "date": 9,
        "day": "星期二"
      },
      "slot": {
        "morning": [true, 20, 5],
        "afternoon": [true, 20, 6],
        "evening": [false, 0, 0]
      }
    },
    {
      "date": {
        "year": 2014,
        "month": 12,
        "date": 10,
        "day": "星期三"
      },
      "slot": {
        "morning": [true, 20, 5],
        "afternoon": [true, 20, 6],
        "evening": [false, 0, 0]
      }
    },
    {},
    {},
    {},
    {},
    {}
  ]
}
```

## new_reservation

确认预约页面。

用户确认后，将下列信息以 POST 方式发送到地址`/concierge/reserve/submit`：

- `hospitalId`（医院 ID）
- `departmentId`（科室 ID）
- `doctorId`（医生 ID）
- `resvDate`（预约日期，格式为`yymmdd`）
- `resvTime`（预约时间，可为`morning`、`afternoon`或者`evening`）
- `day`（预约时间，星期几，例如`星期三`）

POST 数据的格式必须为`x-www-form-urlencoded`，注意，不能为`form-data`或`raw`。

该页面可用参数如下：

### detail

```
{
  "username": "username",
  "userId": 12,
  "hospital": "协和医院",
  "hospitalId": 123,
  "department": "口腔科",
  "departmentId": 1,
  "doctor": "程序",
  "doctorId": 1,
  "doctorTitle": "实习生",
  "date": "141213",
  "time": "morning",
  "price": 288,
  "userTelephone": "18612345678",
  "userSocialId": "120103199001242333",
  "userRealName": "刘阳河",
  "day": "星期三"
}
```

## reservation

预约详情页面。

该页面可用参数如下：

### username

```
username
```

### userRealName

```
刘阳河
```

### userTelephone

```
18600864604
```

### userSocialId

```
12010319901224923X
```

### resvDetail **(Newly updated!)**

source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 3-1-5

备注：status的含义见 SAD－API 3-1-1

```
{
  "code": 0,
  "message": "success",
  "reservation_id": 12345,
  "date": "2014-12-25",
  "period": "morning",
  "hospital_name": "XX hospital",
  "department_name": "psychology",
  "doctor_id": 1,
  "doctor_name": "szm",
  "price": "998.00",
  "status": "000000",
  "status_msg": "在线支付，已付款",
  "submission_date": "2014-12-15 15:11:00" 
}
```

### doctorDetail

source: [SAD-API](https://www.icloud.com/pages/AwBWCAESELfscGqh251x72dVAPw-RTAaKoOre-SBt5dgGHzNMk7dkN4oP1JI58OaQ1SRQgTxXmC4Vi3UCMwYyXygtwMCUCAQEEIOH8qz7PGiWSArWvJsrXyn4gJeOs2Jg77huO9tu6--oH#SAD_API) 2-2-5

```
{
  "id": 1,
  "name": "张三",
  "hospital": "协和医院",
  "department": "口腔科",
  "title": "副主任医师",
  "description": "擅长治疗xxx",
  "photo_id": "fa7f282d1a52ddc",
  "price": 288
}
```

### state

如果为一般情况：

```
normal
```
如果是新预约完成后跳转而来：

```
success
```