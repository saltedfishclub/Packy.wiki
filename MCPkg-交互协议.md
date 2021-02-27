`GET /api/v1/databases` MediaType: `application/json` 获取维护中的仓库列表  
仓库元信息示例：
```json
[
  {
    "name": "official"
    "interval" "1",
    "file": "URL-TO-CACHE"
  }
]
```
Internal 单位为小时，file 为真正的下载点