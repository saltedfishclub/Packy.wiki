`GET /api/v1/databases` MediaType: `application/json` 获取维护中的仓库列表  
仓库元信息示例：
```json
[
  {
    "name": "official"
    "interval" "1",
    "file": "URL-TO-DATABASE"
  }
]
```
Internal 单位为小时，file 为真正的下载点，以及 file 不要变动，变动后请自行 302 跳转到修正后的地址