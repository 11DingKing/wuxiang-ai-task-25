# BENZHI_README

## 项目说明

- 项目：11DingKing/wuxiang-ai-task-25
- 项目用途：WuxiangAIHub 面向五象新区企业、跨境线路运营人员、服务机构、园区审核员和 OPC 社区运营者，管理人工智能项目从申报、算力配额、跨境数字线路、服务采购到场景验收的完整生命周期。平台对应“北上广研发 + 广西集成 + 东盟应用”的协作路径，并把企业服务、算力资源、远程教育、远程医疗、无人配送和 OPC 创业载体放在同一套可追溯流程中。
- Go 工具链：`golang:1.26`
- 前端工具链：无

## 标准构建、运行和测试命令

进入容器后执行：

```bash
# 编译
cd '/app' && GOTOOLCHAIN=local go build ./...

# 启动
cd '/app' && GOTOOLCHAIN=local go run ./cmd/hubctl
cd '/app' && GOTOOLCHAIN=local go run ./cmd/wuxiangai

# 测试
cd '/app' && GOTOOLCHAIN=local go test ./...
```

## Docker 构建和进入容器

```bash
chmod +x build_benzhi_docker.sh
./build_benzhi_docker.sh benzhi-task-145-amd64 linux/amd64
./build_benzhi_docker.sh benzhi-task-145-arm64 linux/arm64
docker run -it benzhi-task-145-amd64:latest
docker run -it --platform linux/arm64 benzhi-task-145-arm64:latest
```

## 题目验证命令

1. 预期退出码 1：`go test ./internal/hub -run ^TestAIOfferCountryListIsolation$ -count=1`

## Bug 复现

Bug 现象、触发步骤和完整错误信息见 `BUG_REPRO.md`。
