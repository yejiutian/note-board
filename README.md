# Note Board

一个极简的 Vue 3 + Go 便签板，作为多人协作开发的小项目骨架。

## 结构

- `server/`：Go 标准库 HTTP API（内存存储，无第三方依赖）
- `web/`：Vue 3 + Vite 前端

## 运行

```bash
cd web && npm install && npm run dev     # 前端 http://127.0.0.1:5173
cd server && go run .                     # 后端 http://127.0.0.1:8080
```

构建前端后，Go 会自动托管 `web/dist` 静态文件，只需运行后端：

```bash
cd web && npm install && npm run build
cd server && go run .
```

测试：

```bash
cd server && go test ./...
```

## 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 健康检查 |
| GET | `/api/notes` | 便签列表 |
| POST | `/api/notes` | 新增便签 `{"text":"..."}` |
| DELETE | `/api/notes/{id}` | 删除便签 |

## 后续待办（每次推进一小项）

- [ ] 后端持久化到 SQLite，重启后便签不丢失
- [ ] 前端支持编辑已有便签
- [ ] 便签增加完成状态与筛选
- [ ] 后端增加按关键字搜索接口
- [ ] 增加输入长度校验与错误提示
- [ ] 补充更多单元测试（并发、边界条件）
- [ ] 前端增加深色模式
- [ ] 添加一条一键启动脚本 / Makefile
- [ ]  README 补充部署说明

最近更新：2026-12-25
