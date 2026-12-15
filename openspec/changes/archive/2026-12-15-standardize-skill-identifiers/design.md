## Context

本包单独发布，技能也能独立安装。调用名称需在完整技能集合中唯一。

## Decisions

使用小写短横线分词。语言、框架或领域限定范围，按需加版本和具体职责。只改技能标识，保留命令、包名和配置键。

## Migration Plan

| 原标识 | 新标识 |
|---|---|
| `bootstrap-vue3` | `vue-3-bootstrap` |
| `element-plus-vue3` | `vue-3-element-plus` |
| `layui-vue3` | `vue-3-layui` |
| `vant-vue3` | `vue-3-vant` |

## Risks / Trade-offs

旧名称的显式调用需同步迁移。避免复制目录形成双重触发。若要回退，按上表逆向恢复目录、声明和各调用入口。
