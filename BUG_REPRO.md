# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

巡检工单列表接口返回的数据不干净，麻烦帮我修一下。前端解析直接炸了。

复现（服务默认监听 :56574）：
1. 建计划 s2，走到孤岛已建立
2. POST /plans/s2/inspect 报一次缺陷（带 idempotency key），服务端生成 1 张工单
3. GET /plans/s2/work-orders

实际返回：
  [null,{"id":"s2-wo-be86b8ec8297c673","plan_id":"s2","finding":"infrared 60.0c cell 3.20v",...}]
  条数 2，其中 1 条是 null

工单确实只生成了 1 张（重复 POST 同一个 idempotency key 也还是这一张，幂等是对的），
但列表接口硬是多带出一个 null。运维台按这个列表的长度显示「待处理工单 N 张」，现在 1 张显示成 2 张；
移动端解析到 null 那一项直接抛空指针，整个工单页打不开。
计划下工单为 0 张时也一样，会返回一串 null。

期望：GET /plans/{id}/work-orders 的条数就等于该计划实际的工单数，每一条都是真实工单对象，没有 null；
该计划没有工单时返回空列表。工单的生成、幂等和状态流转都不用动。

请修复，修复后 go test ./... -count=1 要全绿。

## 含 Bug 版本

- 仓库：11DingKing/go-eb409f-t013-02
- 仓库地址：https://github.com/11DingKing/go-eb409f-t013-02.git
- parent SHA：20afc99729128f0be3f5b450497eb7d684996727

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/go-eb409f-t013-02.git bug-repro
cd bug-repro
git checkout --detach 20afc99729128f0be3f5b450497eb7d684996727
go test ./internal/store/ -run "^TestWorkOrderRoundTrip$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/store/ -run "^TestWorkOrderRoundTrip$" -count=1 -v
=== RUN   TestWorkOrderRoundTrip
    store_test.go:41: work orders for plan = 4, want 2
--- FAIL: TestWorkOrderRoundTrip (0.00s)
FAIL
FAIL	ejina-microgrid/internal/store	0.024s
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
$ go test ./internal/store/ -run "^TestWorkOrderRoundTrip$" -count=1 -v
=== RUN   TestWorkOrderRoundTrip
    store_test.go:41: work orders for plan = 4, want 2
--- FAIL: TestWorkOrderRoundTrip (0.00s)
FAIL
FAIL	ejina-microgrid/internal/store	0.001s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向复现命令在修复前失败、修复后通过（exit 0）。
GET /plans/{id}/work-orders 的条数等于该计划实际工单数，列表中不含 null 元素。
该计划无工单时返回空列表，不返回 null 元素。
工单生成、幂等键收敛与状态流转行为不变。
go test ./... -count=1 -timeout=300s 与 go test -race ./... -count=1 -timeout=600s 全绿。
go build ./...、go vet ./... 通过，gofmt -l . 无输出。
只修改生产代码；不得新增、删除、改写或跳过任何 *_test.go 中的测试与断言。
linux/amd64 与 linux/arm64 两个架构上结果一致。
