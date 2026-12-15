<h1 align="center">PiperLiu Skills</h1>

<p align="center">
  <strong>智能体技能图录</strong><br>
  <em>An illustrated field guide to thirteen agent skills</em>
</p>

<p align="center">
  <a href="#inquiry">提问</a> ·
  <a href="#ideas">构思</a> ·
  <a href="#engineering">工程</a> ·
  <a href="#visual">设计</a> ·
  <a href="#install">安装 / Install</a>
</p>

<a name="inquiry"></a>

## I. 提问与判断 · Inquiry

<table>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/three-blunt-mentors.jpg" width="240" alt="Engraved portraits of Wolfgang Pauli, Richard Feynman, and Rosalind Franklin"></td>
    <td>
      <p><strong>三位导师</strong> · <a href="skills/three-blunt-mentors/SKILL.md"><code>$three-blunt-mentors</code></a></p>
      <p lang="zh-CN">当智能体把推测写成定论时，不妨借三位导师的视角复核提案。泡利追问什么能推翻结论，费曼拆解背后的机制，富兰克林核查证据与实验对照。</p>
      <p>When an agent presents conjecture as fact, revisit the proposal through three lenses. Wolfgang Pauli looks for counterexamples, Richard Feynman probes the mechanism, and Rosalind Franklin examines the evidence and controls.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/ask-deeper.jpg" width="240" alt="A magnifying glass over the inner chambers of a nautilus"></td>
    <td>
      <p><strong>再问一层</strong> · <a href="skills/ask-deeper/SKILL.md"><code>$ask-deeper</code></a></p>
      <p lang="zh-CN">讨论几轮仍在原地打转，可能是因为有个前提一直没人质疑。把这个前提变成一个具体问题，说明答案会怎样改变判断，再设计一个小实验来求证。</p>
      <p>When a debate keeps circling back, uncover the assumption everyone has taken for granted. Show how the answer could change the decision and propose a small test.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/be-zym.jpg" width="240" alt="Zhang Yiming studying a notebook"></td>
    <td>
      <p><strong>独立思考</strong> · <a href="skills/be-zym/SKILL.md"><code>$be-zym</code></a></p>
      <p lang="zh-CN">当智能体一味附和你的判断时，借鉴张一鸣的工作习惯，回到一手材料和用户的实际处境。主动寻找反例，用一次可逆的小尝试检验判断。</p>
      <p>An agent may agree too readily. Drawing on Zhang Yiming’s approach, examine firsthand evidence and the user’s circumstances, seek counterexamples, and test the idea with a small, reversible experiment.</p>
    </td>
  </tr>
</table>

<a name="ideas"></a>

## II. 构思与取舍 · Ideation

<table>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/idea-storm.jpg" width="240" alt="Four swallows taking flight above an open notebook"></td>
    <td>
      <p><strong>发散构思</strong> · <a href="skills/idea-storm/SKILL.md"><code>$idea-storm</code></a></p>
      <p lang="zh-CN">如果十个点子只是同一个想法的变体，让四个智能体从不同角度独立构思。合并相近的提议，给那些暂时看不出可行性的想法留一轮机会。</p>
      <p>When ten suggestions are variations on one idea, ask four agents to brainstorm independently from different perspectives. Group related proposals and save feasibility judgments for the next round.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/explore-exploit.jpg" width="240" alt="A mountain path forks between the valley and a high ridge"></td>
    <td>
      <p><strong>探索与利用</strong> · <a href="skills/explore-exploit/SKILL.md"><code>$explore-exploit</code></a></p>
      <p lang="zh-CN">熟悉的做法容易让人忽略其他路径。把当前首选与几种基于不同假设的方案放在一起，比较各自的代价与潜在收益，说明哪些证据会改变选择。</p>
      <p>A familiar option can crowd out promising alternatives. Compare the current favorite with approaches built on different assumptions, weigh the trade-offs, and identify what evidence would change the decision.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/grill-me-batch.jpg" width="240" alt="Architectural studies on a drafting board"></td>
    <td>
      <p><strong>集中审议</strong> · <a href="skills/grill-me-batch/SKILL.md"><code>$grill-me-batch</code></a></p>
      <p lang="zh-CN">需求没定，逐条追问又容易打断思路。把影响实现的设计决策和建议选项汇集到一张本地网页表单，只追问未决事项，等你确认方案后再写代码。</p>
      <p>One question at a time can interrupt design work. Review key decisions and recommendations in a single local form. Follow up only on unresolved points and wait for approval before coding.</p>
    </td>
  </tr>
</table>

<a name="engineering"></a>

## III. 工程与维护 · Engineering

<table>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/keep-going.jpg" width="240" alt="A mountaineer following a ridge to the summit"></td>
    <td>
      <p><strong>继续推进</strong> · <a href="skills/keep-going/SKILL.md"><code>$keep-going</code></a></p>
      <p lang="zh-CN">智能体可能刚改完代码就宣布完成，关键流程却还没跑通。对照最初的验收标准查明原因，换条路径继续做，直到能验证结果或说清具体障碍。</p>
      <p>An agent may report success before the critical workflow runs. Revisit the acceptance criteria, investigate the failure, and try another route until you can verify the result or identify a concrete blocker.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/tiered-delegation.jpg" width="240" alt="A conductor directing a small string ensemble"></td>
    <td>
      <p><strong>分层协作</strong> · <a href="skills/tiered-delegation/SKILL.md"><code>$tiered-delegation</code></a></p>
      <p lang="zh-CN">批量修改和反复跑测试容易耗尽主模型的配额。由主智能体负责诊断与设计，把范围明确的工作交给使用独立配额的智能体，再用真实案例验收。</p>
      <p>Repetitive edits and tests can drain the lead model’s quota. Keep diagnosis and design with the lead, delegate bounded work to agents on a separate quota, and verify real cases.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/soft-repo-care.jpg" width="240" alt="A leafy pear branch and pruning shears"></td>
    <td>
      <p><strong>轻量整理</strong> · <a href="skills/soft-repo-care/SKILL.md"><code>$soft-repo-care</code></a></p>
      <p lang="zh-CN">几轮迭代后，相同逻辑散落多处，旧文件也逐渐堆积。保留现有行为和模块边界，合并重复实现，清理确认无用的代码，用针对性检查防止问题重现。</p>
      <p>Repeated changes leave behind duplicate logic and obsolete files. Consolidate duplicate implementations, remove confirmed dead code, and add focused checks while preserving behavior and module boundaries.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/hard-repo-care.jpg" width="240" alt="A stone arch bridge with exposed wooden centering"></td>
    <td>
      <p><strong>架构重构</strong> · <a href="skills/hard-repo-care/SKILL.md"><code>$hard-repo-care</code></a></p>
      <p lang="zh-CN">一个小改动总要牵动多个模块时，沿关键流程追查依赖和数据流。根据证据调整模块边界，用回归测试和端到端测试验证行为，实测性能变化。</p>
      <p>When a small change repeatedly touches many modules, trace dependencies and data flow. Revise boundaries where warranted, run regression and end-to-end tests, and measure performance against a baseline.</p>
    </td>
  </tr>
</table>

<a name="visual"></a>

## IV. 视觉与设计 · Design

<table>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/delta-transfer.jpg" width="240" alt="A pantograph reproducing a ginkgo leaf at a different scale"></td>
    <td>
      <p><strong>迁移改进</strong> · <a href="skills/delta-transfer/SKILL.md"><code>$delta-transfer</code></a></p>
      <p lang="zh-CN">直接模仿范例容易丢掉原作的特点。对照原稿 A 和你更喜欢的修订稿 B，找出哪些改动真正起了作用，再把适用的改法迁移到新作品 C。</p>
      <p>Imitation can erase what makes a work distinctive. Compare draft A with the preferred revision B, identify which changes helped, and carry those improvements into a new work C.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/ui-design-better.jpg" width="240" alt="Page layout studies and a set square"></td>
    <td>
      <p><strong>界面设计</strong> · <a href="skills/ui-design-better/SKILL.md"><code>$ui-design-better</code></a></p>
      <p lang="zh-CN">界面看起来整齐，用户却找不到下一步。沿真实任务检查信息层级、交互反馈和文案，调整设计后，在不同屏幕尺寸下验证关键状态和操作路径。</p>
      <p>A tidy interface can still leave people unsure what to do next. Follow a real task to refine hierarchy, feedback, and copy, then check key states across screen sizes.</p>
    </td>
  </tr>
  <tr>
    <td width="30%" align="center"><img src="docs/illustrations/svg-to-gif.jpg" width="240" alt="A galloping horse above a Victorian zoetrope"></td>
    <td>
      <p><strong>逐帧动画</strong> · <a href="skills/svg-to-gif/SKILL.md"><code>$svg-to-gif</code></a></p>
      <p lang="zh-CN">手工制作动画，改一次节奏就可能要重画许多帧。用脚本逐帧绘制 SVG，再用 resvg 和 FFmpeg 输出循环 GIF，控制时序、尺寸和文件大小。</p>
      <p>Retiming a diagram by hand can mean redrawing many frames. Generate SVG frames in code and render a looping GIF with resvg and FFmpeg to control timing, dimensions, and file size.</p>
    </td>
  </tr>
</table>

<a name="install"></a>

## 安装与调用 · Setup

在 Codex 中，前三章的技能须点名调用，例如 `$ask-deeper`。第四章的三个技能也可由 Codex 根据任务自动选择。

In Codex, invoke the skills in sections I–III by name, such as `$ask-deeper`. Codex can also select the three skills in section IV automatically.

```sh
git clone https://github.com/PiperLiu/piperliu-skills.git
cd piperliu-skills
```

将所需技能的整个目录复制到对应工具的技能目录。以下示例将 `ask-deeper` 安装到 Codex，保留已有安装。

Copy the entire directory for each skill you want. This example installs `ask-deeper` for Codex and leaves an existing installation intact.

```sh
dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
if [ ! -e "$dest/ask-deeper" ] && [ ! -L "$dest/ask-deeper" ]; then
  cp -R skills/ask-deeper "$dest/"
fi
```

<details>
<summary>GitHub Copilot · CLI / VS Code</summary>

从本地仓库为各技能创建符号链接。使用期间请保留仓库目录。

Link the skills from your local checkout. Keep the checkout in place while the links are in use.

```sh
mkdir -p "$HOME/.copilot/skills"
for skill in skills/*; do
  target="$HOME/.copilot/skills/${skill##*/}"
  test -e "$target" || test -L "$target" || ln -s "$PWD/$skill" "$target"
done
```

</details>

## 贡献 · Contributing

欢迎分享在实际项目中反复使用过的方法。请说明它解决的问题、适用范围和验证方式。

Contributions are welcome. Start with the [skill template](templates/skill-template/SKILL.md) and describe the recurring problem, when the skill applies, and how you verified it. See the [repository guidelines](AGENTS.md).

[MIT License](LICENSE) · 插图由 AI 生成 / AI-generated illustrations
