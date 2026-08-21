# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

服务机构发布越南覆盖范围后，原始国家列表被外部修改，已发布服务的匹配结果随之漂移。先不要修改目标仓库代码，请调查产品发布时是否真正取得了覆盖国家集合的所有权，指出产生共享底层数据的 Go 方法和污染过程，并用服务覆盖的复现用例证明判断。

## 含 Bug 版本

- 仓库：11DingKing/wuxiang-ai-task-25
- 仓库地址：https://github.com/11DingKing/wuxiang-ai-task-25.git
- parent SHA：ce26625d81727a4c84ca29fa88e0d8166416a770

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/wuxiang-ai-task-25.git bug-repro
cd bug-repro
git checkout --detach ce26625d81727a4c84ca29fa88e0d8166416a770
go test ./internal/hub -run ^TestAIOfferCountryListIsolation$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/hub -run ^TestAIOfferCountryListIsolation$ -count=1
--- FAIL: TestAIOfferCountryListIsolation (0.00s)
    ai_service_test.go:418: offer countries leaked: ai resource capacity exhausted
FAIL
FAIL	wuxiangaihub/internal/hub	0.052s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/hub -run ^TestAIOfferCountryListIsolation$ -count=1
--- FAIL: TestAIOfferCountryListIsolation (0.00s)
    ai_service_test.go:418: offer countries leaked: ai resource capacity exhausted
FAIL
FAIL	wuxiangaihub/internal/hub	0.001s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

先不要改动目标仓库。结论必须命中 internal/hub/ai_registry.go 的 AIRegistry.AddOffer 的具体符号和失效机制，并解释它如何造成题面症状；固定定向命令 定向: go test ./internal/hub -run ^TestAIOfferCountryListIsolation$ -count=1 在 main 上应能复现现象，相关回归仍需可执行，目标仓库零改动，代码、测试和配置保持不变。
