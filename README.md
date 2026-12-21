<p align="center">
  <img src="./assets/kmode.svg" width="100%" alt="Kmode · 面向 Codex Desktop 的开发技能">
</p>

<h3 align="center">你定目标，Codex 做到能验收。</h3>

<p align="center">
  <a href="#start">快速开始</a>　·　<a href="#example">看个例子</a>　·　<a href="./skills/kmode/SKILL.md">阅读技能原文</a>
</p>

<br>

Kmode 是一个按需调用的 Codex 技能。用 `$kmode` 说清想拿到的结果，具体做法交给 Codex。它会先查项目约定，遇到会改变结果的选择，再拿具体例子和你确认。

<a id="start"></a>

## 快速开始

**01　安装**　把这句话发给 Codex Desktop。

```text
请从 https://github.com/kymeo/Kmode 安装 skills/kmode 到个人技能目录，保留显式调用设置。
```

**02　使用**　在项目里选中 `$kmode`，接着说需求。

```text
$kmode 给订单页加一个「导出全部」按钮。先在本地跑通，别上线。
```

<details>
<summary>手动安装与旧版迁移</summary>

将 <a href="./skills/kmode">skills/kmode</a> 整个文件夹复制到 <code>~/.agents/skills/</code> 下，保留其中的 <code>agents/openai.yaml</code>。如果技能列表没有刷新，重启 Codex Desktop。

从旧版升级时，先核对旧技能链接和全局规则的归属。多个客户端可能共用一份规则文件。保留个人配置和项目仍在用的 <code>.k/</code> 资料。新版无需初始化项目，也不再维护旧命令。

</details>

<a id="example"></a>

## 「全部」到底是多少条？

当前页显示 **10** 条订单，筛选命中 **23** 条，账号一共能看 **120** 条。三个数字都说得通。

如果项目已有导出约定，Codex 可以直接照做。查不到明确依据时，Kmode 会把选择说具体。

> 我建议导出筛选命中的 **23 条**，这样翻页不会影响结果。你想保留筛选条件，还是导出账号下全部 **120 条**？

选了 23 条，这个例子就成了验收标准。打开导出的文件，逐一核对订单编号。即使漏了一单、又重复了一单，行数恰好正确，也能发现问题。

## 换个任务试试

| 场景 | 发给 Codex |
| :--- | :--- |
| 从零开发 | `$kmode` 做个本地书签页，能搜标题，关掉再打开书签还在。 |
| 只读排查 | `$kmode` 查一下为什么付款成功后还显示待支付。先给证据，别改数据。 |
| 接续工作 | `$kmode` 继续修导出取消的问题。上次测的是旧版本，先看现在还会不会生成文件。 |

改一处文案、解释一段代码，直接用原生 Codex 就好。Kmode 只在点名时启用，不会自动获得发布或修改线上数据的权限。

---

<p align="center">
  <a href="./skills/kmode/agents/openai.yaml">调用设置</a>　·　<a href="./evals/cases.md">验收用例</a>　·　<a href="./LICENSE">MIT License</a>　·　<a href="./NOTICE">来源</a>
</p>
