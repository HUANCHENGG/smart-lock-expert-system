# 智能门锁专家系统

基于 Hermes Agent 的垂直领域 AI 专家系统，为智能门锁产品全生命周期提供专业支持。

## 五大专家

| 专家 | Skill | 职责 |
|------|-------|------|
| 需求分析专家 | `lock-requirements` | 场景挖掘、MoSCoW 优先级排序、安全等级制定、查漏补缺 |
| 硬件专家 | `lock-hardware` | 原理图审查、器件选型、功耗续航设计、认证合规 |
| 软件专家 | `lock-software` | 固件架构、驱动开发、OTA、通讯协议、App/云端 |
| 测试专家 | `lock-testing` | 单元测试、集成测试、安全测试、续航测试、缺陷管理 |
| 知识库专家 | `lock-knowledge` | 知识沉淀、故障案例、最佳实践、培训材料 |

## 架构覆盖

```
需求层 → 硬件层 → 固件层 → 通讯层 → 安全层 → 测试层 → 生产层
  ↓        ↓        ↓        ↓        ↓        ↓        ↓
lock-   lock-    lock-   lock-    lock-    lock-    lock-
require- hardware software comm     security testing  prod
ments             -arch           -root            -mft
```

## 使用方式

在 Hermes Agent 中加载 skill：

```
/skill lock-requirements  # 需求分析
/skill lock-hardware      # 硬件设计
/skill lock-software     # 软件开发
/skill lock-testing      # 测试验证
/skill lock-knowledge    # 知识查询
```

## 适用场景

- 智能门锁新品 0→1 开发
- 现有产品功能迭代与优化
- 竞品分析与差异化定位
- 硬件方案选型与评审
- 固件架构设计与代码实现
- 测试策略制定与执行
- 量产问题诊断与解决
