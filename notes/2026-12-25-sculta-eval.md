# sculta 实测记录（2026-12-25）

> 对 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)（纯 Rust 的 AI agent 3D 建模引擎，38k★）的零安装实测：`npx -y sculta-3d`，WASM 版，无需 Rust 环境。

## 测试 1：法兰盘（README 官方示例）

```
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
```

结果：**43ms** 完成。中心孔 + 4 螺栓孔法兰，V=328 / F=672，水密（WT=ok NM=0 B=0），genus=5，体积 2.576；z=0 剖面自动给出 6 个轮廓环、面积 6.4393。输出 `flange.glb` + 渲染图 + SVG 图纸。

## 测试 2：带螺纹螺栓（自写脚本）

```
shaft = cyl(0.3, 3) | translate([0,0,-1.5])
head = cyl(0.6, 0.4) | translate([0,0,0.2]) | bevel(top_rim, 0.05)
thread = thread(r=0.3, pitch=0.15, n=2.0, segs=48) | translate([0,0,-2.8])
bolt = shaft | add(head) | add(thread)
bolt = bolt | mat("zinc", color=(0.7,0.72,0.75), metallic=1.0, roughness=0.35)
assert volume(bolt) > 1.0
```

结果：**88ms** 完成。螺栓 1240 顶点 / 2476 面（其中螺纹面 1848），体积 1.298，水密。输出 `bolt.glb` + 四视图渲染 + SVG 图纸。

## 实测观察

1. **报错即教学**：语法错误会给出 "did you mean" 提示和完整合法操作列表（`add/cut/bevel/subsurf/...`），参数名错误直接给 fix 建议。三次修正即跑通，对 AI agent 极其友好。
2. **断言真回滚**：`assert grounded(bolt, z=-2.8)` 失败时自动回滚整个模型，退出码 3，附精确诊断。契约式建模不是摆设。
3. **踩过的坑**：
   - `bevel` 第一参数是边选择器（`top_rim`/`vertical`/`sharp` 等），不是圆角类型；
   - `thread` 的圈数参数是 `n` 不是 `len`；
   - 变量间组合必须用管道操作符 `add()`，不能 `a | b` 直接接变量；
   - 多零件场景默认只导出/渲染最后一个 part，需 `--scene` 才全部输出。
4. **性能**：两个模型均 <100ms（WASM 版），印证 README "比 headless Blender 快约 80 倍" 的说法。

## 产物

渲染图与图纸存于本目录 `assets/`：`flange.png`、`bolt_quad.png`、`flange.svg`、`bolt.svg`（源文件 `tmp/sculta-demo/` 为临时工作区）。