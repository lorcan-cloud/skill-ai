- 适用入口：https://2api.aiwanwu.cc


### 验证结论（已核实）

- 代码验证通过：尺寸分档与回退规则已实现。
    - size="" / auto / 非法格式 -> 2K
    - 1024x1024 -> 1K
    - 3840x2160 / 2160x3840 -> 4K
    - 其余按像素阈值：<= 2560*1440 为 2K，> 2560*1440 为 4K
- 域名连通性验证通过：/v1/images/generations 无效 Key 返回 401（网关在线、鉴权生效）。
- 路由验证通过：
    - /v1/images/generations
    - /v1/images/edits
    - /images/generations（别名）
    - /images/edits（别名）

### 对外统一入口

| 项 | 规范 | 说明 |
| --- | --- | --- |
| 主 Base URL（推荐） | https://2api.aiwanwu.cc | 对外标准口径 |
| 主接口 | POST /v1/images/generations | 推荐首选 |
| 编辑接口 | POST /v1/images/edits | 底图/遮罩编辑 |
| 别名接口 | /images/generations、/images/edits | 建议文档仍统一写 /v1 |

### 尺寸与计费档位（核心）

> 客户必须传分辨率字符串（宽x高），不要传 1K/2K/4K 文本。

| 档位 | size 示例 | 单价 |
| --- | --- | --- |
| 1K | 1024x1024 | 0.05 |
| 2K | 1536x1024、1024x1536、1792x1024、1024x1792、2048x2048、2048x1152、1152x2048，以及像素数 <= 2560*1440 的其他合法尺寸 | 0.10 |
| 4K | 3840x2160、2160x3840，以及像素数 > 2560*1440 的其他合法尺寸 | 0.20 |

> 默认回退： size 为空、auto 或非法格式时，按 2K 处理。

### 请求字段建议

| 字段 | 建议值 | 说明 |
| --- | --- | --- |
| model | gpt-image-2 | 推荐显式传 |
| prompt | 英文优先 | 减少歧义，稳定复现 |
| size | 1024x1024 / 1536x1024 / 3840x2160 | 分别对应 1K/2K/4K |
| n | 1 | 便于计费核对 |
| output_format | png | 本地解码保存流程最直接 |
| quality | low 起步 | 先稳连通再升质量 |

### 标准 Raw HTTP 用法（推荐）

>优先用 Raw HTTP，避免 SDK 封装差异造成误判。

```json
POST https://2api.aiwanwu.cc/v1/images/generations
Authorization: Bearer sk-你的API_KEY
Content-Type: application/json

{
  "model": "gpt-image-2",
  "prompt": "A clean product poster with clear subject and soft studio lighting",
  "size": "1024x1024",
  "quality": "low",
  "n": 1,
  "output_format": "png"
}
```

返回后优先取 data[0].b64_json，Base64 解码写入 PNG；若返回 URL，则按 URL 下载。

### Responses 写法（走 /v1/responses 时）
>图片工具场景应把尺寸写在 tools[].size。系统会尝试从顶层 size 兜底解析，但对外规范建议写在工具内。

```json
{
  "model": "gpt-5.4-mini", 
  "input": "生成一张海报风格的城市夜景图",
  "tools": [
    {
      "type": "image_generation",
      "model": "gpt-image-2",
      "size": "1024x1024"
    }
  ],
  "tool_choice": { "type": "image_generation" }
}
```


### 常见错误与纠正

- 错误："size":"1K"；正确："size":"1024x1024"
- 错误：认为不传 size 就是 1K；实际：默认回退是 2K
- 错误："1024*1024" 或 "1024"；正确：必须是 宽x高
- 错误：把客户端工具结果当接口可用性结论；建议：以 Raw HTTP 请求结果为准

### 验收清单（上线/排障）

- URL 使用 /v1/images/generations
- Authorization 使用真实可用 API Key
- model=gpt-image-2，size 为合法分辨率字符串
- 响应可取到 data[0].b64_json 或可下载 URL
- 输出文件存在、大小大于 0，分辨率符合请求尺寸