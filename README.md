# Visual Style Skill Builder

把一组风格参考图分析成清晰、可执行的视觉规则，并经过实际生图测试，最终生成一套能够跨主题稳定复现该风格的专用图像生成 Skill。


## 能帮你做什么

- 分析构图、主体、色彩、光线、材质、纹理和文字等风格特征。
- 区分必须保留、可以变化和需要避免的视觉表现。
- 把难以描述的视觉感受转化为可以量化的尺寸、色彩、构成与变化规则。
- 编写目标 Skill，并通过文字输入和参考图输入进行生图测试。
- 整理目标 Skill 目录，输出可公开发布的版本。

它不是让 AI 临时模仿几张图片，而是先建立可描述的风格系统，再通过测试反复修正规则，最终生成能够跨主题稳定复现该风格的图像。

适合整理个人作品、品牌视觉、插画、摄影、海报、拼贴和其他具有统一视觉语言的图像系列。

---


## 使用案例

<table>
  <tr>
    <th width="33%">输入图组</th>
    <th width="33%">输出目标 Skill</th>
    <th width="33%">目标 Skill 生成样例</th>
  </tr>
  <tr>
    <td>韩国艺术家 Taehyoung Jeon 植物插画<br><a href="https://marimarijeon.com/">marimarijeon.com</a></td>
    <td><a href="https://github.com/qianyuning/graphic-plant-totems">Skill: graphic-plant-totems</a><br>风格描述：根据具体植物名称或植物照片，对植物的叶片、枝干与生长形态进行图形化重构，以高对比色彩和手绘肌理，生成鲜明而富有生命力的植物插画。</td>
    <td><img src="examples/Graphic Plant Totems.png" alt="Graphic Plant Totems" width="100%"></td>
  </tr>
</table>

---


## 你需要准备什么

- **风格图片**：建议 6–12 张；少于 3 张时只能进行初步分析。
- **成对图片**：建议 4–8 对，每对包含原图与风格化结果。
- **混合素材**：也可以同时提供风格图、成对图片、局部图和文字说明。

请尽量提供清晰图片。如果使用联系表，需确保每张作品的主体、纹理和光影仍可辨认。

---


## 使用流程

1. **Gate 1 — 需求确认**：确认输入、交付物、固定条件和参考图用途。
2. **Gate 2 — 风格提取**：确认风格核心、构成规则、变化方式和关键数据。
3. **Gate 3 — 编写与测试**：生成目标 Skill，并通过实际生图持续修正。
4. **Gate 4 — 发布确认**：整理正式名称、README、示例和文件结构。

本 Skill 会分阶段运行，每个阶段的输出均会与你确认后，再进入下一阶段。

---


## 安装方式

```text
git clone --depth 1 https://github.com/qianyuning/visual-style-skill-builder.git ~/.codex/skills/visual-style-skill-builder
```

---


## 使用方式

建议在同一个 Codex 任务中分阶段完成。

##### **Gate 1：确认需求**，必须上传风格图组：

```text
用 $visual-style-skill-builder 分析这组视觉参考，先进行 Gate 1 需求确认。
```

#####  **Gate 2：风格提取**

```text
用 $visual-style-skill-builder 根据已确认的 Gate 1 内容，进行 Gate 2 风格系统提取。
```

如果分析方向不对，可以直接指出问题：

```text
Gate 2 的风格系统需要调整：……
用 $visual-style-skill-builder 根据以上问题，重新优化风格系统提取。
```

##### Gate 3：编写与测试

```text
用 $visual-style-skill-builder 根据已确认的风格系统，进行 Gate 3 目标 Skill 草案编写和生图测试。
```

也可以提供你希望使用的测试任务：

```text
用 $visual-style-skill-builder 继续 Gate 3 测试：
1. 文字输入测试：“……”
2. 文字输入测试：“……”
3. 参考图输入测试：参考图“……”，要求“……”
4. 多参考图测试：参考图“……”，要求“……”
```

##### Gate 4：发布确认

```text
用 $visual-style-skill-builder 进行 Gate 4 发布确认，目标 Skill 的正式名称为“……”。
```

本 Skill 只会整理出可发布文件。安装到本地、上传 GitHub 或公开发布仍需由你自行操作。

---


## 目录结构

```text
visual-style-skill-builder/
├── .gitignore
├── LICENSE
├── SKILL.md
├── README.md
├── agents/openai.yaml
├── examples/
│   └── Graphic Plant Totems.png
└── references/
    ├── project-protocol.md
    ├── style-evidence.md
    ├── domain-decomposition.md
    ├── variation-engine.md
    ├── target-skill-template.md
    └── calibration-rubric.md
```

---


## 使用边界

- 不适合只模仿一张图片或只润色一段 Prompt。
- 素材不足或风格冲突时，会明确标记不确定项或拆分候选方向。
- Gate 4 只生成可发布文件，不会自动安装或公开发布。

---


## License

本项目以 [MIT License](LICENSE) 发布。该许可仅适用于本仓库原创的 Skill 指令、配置与说明文字，不包含第三方图片、艺术作品、姓名、商标或外部链接内容。
