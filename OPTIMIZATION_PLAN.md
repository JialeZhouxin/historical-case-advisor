# 以史为鉴顾问 - 案例匹配能力优化方案

## 📊 当前问题分析

### 现状
- **内置案例库有限**：仅18个精选案例，覆盖面不足
- **搜索能力弱**：主要依赖WebSearch获取零散信息，缺乏结构化案例数据
- **案例质量不稳定**：搜索结果可能包含大量噪音，难以快速定位高质量案例
- **历史事件检索困难**：缺乏专业的历史事件数据库支持

### 影响
- 用户遇到特定领域问题时，可能找不到相关案例
- 案例匹配的准确性和深度受限
- 搜索历史事件耗时长，结果不够权威

---

## 🎯 优化目标

1. **扩展案例来源**：接入专业案例数据库和历史事件数据库
2. **提升搜索能力**：增强历史事件和商业案例的检索能力
3. **用户可配置**：允许用户指定自己的案例数据源
4. **保持质量**：确保案例的权威性和相关性

---

## 💡 优化方案

### 方案一：推荐优质数据源（用户自行访问）

#### 1. 历史事件数据库

##### 🌍 GDELT全球事件数据库
- **简介**：世界上最大的开放政治事件数据库
- **覆盖范围**：1979年至今，100+种语言的全球新闻事件
- **访问方式**：
  - Google BigQuery: `gdelt-bq:gdeltv2.events`
  - API: https://blog.gdeltproject.org/gdelt-geo-2-0-api-debuts/
- **适用场景**：政治事件、国际关系、危机管理、地缘政治
- **使用示例**：
```sql
SELECT EventCode, Actor1Name, Actor2Name, SOURCEURL, SqlDate 
FROM [gdelt-bq:gdeltv2.events] 
WHERE Year = 2016 AND EventCode LIKE '14%'  -- 抗议事件
LIMIT 100
```

##### 📚 维基百科历史事件
- **简介**：免费的百科全书，包含详细的历史事件记录
- **访问方式**：
  - Wikipedia API: https://www.mediawiki.org/wiki/API:Main_page
  - DBpedia (结构化数据): https://www.dbpedia.org/
- **适用场景**：历史人物、历史事件、文化历史
- **使用示例**：
```python
# 使用Wikipedia API搜索历史事件
import wikipedia
wikipedia.search("Battle of Waterloo")
wikipedia.page("Battle of Waterloo").content
```

##### 🏛️ 中国历史文献数据库
- **中国历代人物传记资料库(CBDB)**
  - 网址：https://projects.iq.harvard.edu/cbdb
  - 覆盖：7世纪至19世纪的中国历史人物
  - 适用：中国古代历史案例研究

#### 2. 商业案例数据库

##### 🎓 全球案例发现系统(GCDS)
- **简介**：整合哈佛商学院、清华大学等知名机构的案例
- **内容**：
  - 中国工商管理案例库：1800+篇高质量案例
  - 全球工商管理案例在线：10万+国际案例索引
- **访问方式**：需要高校/机构订阅
- **网址**：http://www.htcases.com/
- **适用场景**：企业管理、战略决策、市场营销

##### 📊 哈佛商学院案例库
- **简介**：全球最权威的商业案例来源
- **网址**：https://www.hbs.edu/faculty/Pages/browse.aspx
- **内容**：7000+商业案例
- **访问方式**：付费购买单个案例（$8.95起）
- **适用场景**：所有商业管理领域

##### 🏢 斯坦福商学院案例库
- **网址**：https://www.gsb.stanford.edu/faculty-research/case-studies
- **特点**：科技创业、创新管理案例丰富
- **适用场景**：创业、科技公司管理

##### 💼 毅伟商学院(Ivey)案例库
- **网址**：https://www.iveypublishing.ca/
- **内容**：9000+案例，覆盖全球
- **特点**：国际化视角，新兴市场案例丰富

#### 3. 开放数据源

##### 📰 新闻档案
- **Google News Archive**: 历史新闻搜索
- **Internet Archive**: https://archive.org/ (网页历史快照)
- **ProQuest Historical Newspapers**: 历史报纸数据库

##### 📖 学术文献
- **Google Scholar**: 学术论文中的案例研究
- **JSTOR**: 人文社科领域的案例研究
- **SSRN**: 社会科学研究网络

---

### 方案二：增强Skill的搜索策略

#### 1. 多源搜索策略

在SKILL.md中增加以下搜索指导：

```markdown
## 案例搜索增强策略

### 搜索优先级
1. **内置案例库**（CASE_LIBRARY.md）- 快速匹配
2. **专业案例数据库**（如用户提供）- 高质量案例
3. **学术文献**（Google Scholar）- 深度分析
4. **新闻档案**（WebSearch + 时间限定）- 真实事件
5. **维基百科**（WebSearch site:wikipedia.org）- 历史背景

### 搜索关键词优化

#### 历史事件搜索
- 使用结构化关键词：`[人物/组织] + [行动] + [结果] + [时期]`
- 示例：`"曹操 提拔 许褚 建立权威 东汉"`
- 英文搜索：`"Napoleon leadership crisis 1812"`

#### 商业案例搜索
- 使用案例库术语：`case study + [公司] + [问题]`
- 示例：`"case study Microsoft transformation Nadella"`
- 中文：`"案例研究 华为 管理变革"`

#### 跨时代类比搜索
- 同时搜索古代和现代案例：
  - `"权力交接 案例" OR "succession planning case"`
  - `"以弱胜强 战略" OR "underdog strategy business"`

### 搜索结果验证
- 优先选择：学术论文、官方传记、权威媒体
- 交叉验证：至少2个独立来源确认关键事实
- 标注不确定性：`[史料有争议]` `[多种说法]`
```

#### 2. 增加案例质量评分机制

```markdown
## 案例质量评分标准

### 评分维度（总分10分）
1. **相关性**（3分）：与用户问题的结构相似度
2. **权威性**（2分）：来源可靠性（学术>媒体>网络）
3. **完整性**（2分）：背景、过程、结果是否完整
4. **可操作性**（2分）：是否有具体行动和结果
5. **时效性**（1分）：是否有现代验证或类似案例

### 案例选择原则
- 优先选择评分≥7分的案例
- 至少包含1个高分案例（≥8分）
- 不同时代/领域的案例组合（古代+现代，中国+国际）
```

---

### 方案三：用户自定义数据源配置

#### 1. 创建配置文件

创建 `CUSTOM_SOURCES.md` 文件：

```markdown
# 自定义案例数据源配置

## 如何配置

用户可以在对话开始时告诉助手：

> "我有以下案例数据源，请优先使用：
> 1. 公司内部案例库：[URL或描述]
> 2. 行业协会案例集：[URL或描述]
> 3. 个人收藏的案例文档：[路径]"

## 配置示例

### 示例1：企业内部案例库
```
我们公司有内部管理案例库，位于：
- SharePoint: https://company.sharepoint.com/cases
- 包含50+个真实管理案例
- 重点关注：组织变革、跨文化管理
```

### 示例2：学术数据库访问
```
我有以下数据库访问权限：
- 哈佛商学院案例库（HBS账号）
- GCDS全球案例发现系统（学校IP）
- 可以搜索这些数据库中的案例
```

### 示例3：特定领域专家
```
我是医疗行业从业者，请优先参考：
- 医疗管理案例：NEJM Catalyst
- 医院管理协会案例库
- 医疗改革相关的政策案例
```

## 助手如何使用

当用户提供自定义数据源后，助手会：
1. 记住这些数据源（在当前对话中）
2. 在案例匹配时优先考虑这些来源
3. 使用WebSearch时添加 `site:` 限定符
4. 在案例引用时注明来源

## 数据源推荐列表

### 通用商业案例
- 哈佛商学院: https://www.hbs.edu/faculty/Pages/browse.aspx
- 斯坦福商学院: https://www.gsb.stanford.edu/faculty-research/case-studies
- GCDS: http://www.htcases.com/

### 历史事件
- GDELT: https://www.gdeltproject.org/
- 维基百科: https://en.wikipedia.org/ (使用 site:wikipedia.org)
- 中国历代人物传记: https://projects.iq.harvard.edu/cbdb

### 行业特定
- 科技创业: Crunchbase案例
- 医疗健康: NEJM Catalyst
- 金融: CFA Institute案例库
- 公共管理: 清华大学公共管理案例中心
```

#### 2. 在SKILL.md中增加配置说明

在SKILL.md的开头增加：

```markdown
## 🔧 高级配置：自定义案例数据源

如果你有特定的案例数据库访问权限，或希望助手优先参考某些来源，可以在对话开始时说明：

**示例**：
> "我有哈佛商学院案例库的访问权限，请在匹配案例时优先搜索HBS案例"

> "我们公司有内部管理案例库（SharePoint链接），请结合这些案例分析"

> "我是医疗行业从业者，请优先参考医疗管理相关案例"

详细配置方法见 [CUSTOM_SOURCES.md](./CUSTOM_SOURCES.md)
```

---

### 方案四：增强WebSearch使用策略

#### 1. 分阶段搜索策略

```markdown
## 案例搜索工作流

### 阶段1：快速匹配（1-2次搜索）
- 搜索内置案例库关键词
- 搜索知名案例（如"华为管理变革案例"）

### 阶段2：深度搜索（3-5次搜索）
如果阶段1未找到合适案例：
- 搜索学术文献：`site:scholar.google.com case study [关键词]`
- 搜索维基百科：`site:wikipedia.org [历史事件]`
- 搜索新闻档案：`[事件] site:nytimes.com OR site:wsj.com`

### 阶段3：跨领域类比（2-3次搜索）
如果仍未找到直接案例：
- 搜索结构相似的其他领域案例
- 搜索历史上的类似模式
- 搜索心理学/社会学原理

### 搜索质量控制
- 每次搜索后评估结果质量（1-10分）
- 如果连续2次搜索得分<5，调整搜索策略
- 最多进行10次搜索，避免过度搜索
```

#### 2. 搜索关键词模板库

创建 `SEARCH_TEMPLATES.md`：

```markdown
# 案例搜索关键词模板库

## 管理类问题

### 新晋管理者建立权威
```
# 中文搜索
"新晋管理者 建立权威 案例"
"内部提拔 管理挑战 案例研究"
"管理者权威 建立 方法"

# 英文搜索
"new manager establish authority case study"
"internal promotion leadership challenge"
"first-time manager case study HBS"

# 历史案例
"历史人物 初任 建立威信"
"曹操 许褚 典韦" (具体人物)
site:wikipedia.org "succession leadership"
```

### 团队冲突处理
```
"团队冲突 解决 案例"
"team conflict resolution case study"
"组织内部矛盾 处理方法"
site:hbr.org "team conflict"
```

## 战略决策类

### 以弱胜强
```
"以弱胜强 战略 案例"
"underdog strategy business case"
"田忌赛马 现代商业"
"asymmetric competition case study"
```

### 转型决策
```
"企业转型 案例研究"
"business transformation case study"
"诺基亚 失败 教训"
"Microsoft Nadella transformation"
```

## 历史事件搜索

### 古代历史
```
site:wikipedia.org "[人物] [事件]"
site:baike.baidu.com "[历史事件]"
"[朝代] [类型事件] 史料"
```

### 现代历史
```
site:gdeltproject.org "[事件类型] [年份]"
"[公司名] crisis management [年份]"
site:nytimes.com "[事件] timeline"
```

## 跨领域类比

### 心理学原理
```
"[问题] psychological principle"
"认知偏差 决策 案例"
"social psychology [情境]"
```

### 博弈论
```
"game theory [场景]"
"囚徒困境 商业应用"
"博弈论 实际案例"
```
```

---

## 📝 实施步骤

### 第一阶段：文档增强（立即实施）
1. ✅ 创建 `OPTIMIZATION_PLAN.md`（本文档）
2. ⬜ 创建 `CUSTOM_SOURCES.md`（用户自定义数据源指南）
3. ⬜ 创建 `SEARCH_TEMPLATES.md`（搜索关键词模板库）
4. ⬜ 创建 `DATA_SOURCES.md`（推荐数据源清单）
5. ⬜ 更新 `SKILL.md`（增加搜索策略和配置说明）
6. ⬜ 更新 `README.md`（说明新增的数据源支持）

### 第二阶段：功能增强（v2.2）
1. ⬜ 在SKILL.md中增加"多源搜索策略"章节
2. ⬜ 增加"案例质量评分"机制
3. ⬜ 增加"搜索结果验证"流程
4. ⬜ 增加"用户自定义数据源"支持

### 第三阶段：测试优化（v2.3）
1. ⬜ 测试不同类型问题的案例匹配效果
2. ⬜ 收集用户反馈
3. ⬜ 优化搜索关键词模板
4. ⬜ 扩充推荐数据源列表

---

## 🎯 预期效果

### 优化前
- 案例匹配成功率：~60%
- 平均搜索次数：2-3次
- 案例来源：主要依赖内置库+零散搜索

### 优化后
- 案例匹配成功率：~85%+
- 平均搜索次数：3-5次（更有针对性）
- 案例来源：内置库 + 专业数据库 + 学术文献 + 用户自定义

### 用户体验提升
- ✅ 更丰富的案例选择
- ✅ 更权威的案例来源
- ✅ 更精准的案例匹配
- ✅ 支持用户自定义数据源
- ✅ 更快的搜索速度（有针对性）

---

## 💡 使用建议

### 对于普通用户
- 直接使用，助手会自动使用优化后的搜索策略
- 如果有特定领域需求，可以在对话开始时说明

### 对于高级用户
- 配置自己的数据源（见CUSTOM_SOURCES.md）
- 指定优先搜索的案例库
- 提供行业特定的案例资源

### 对于企业用户
- 可以配置企业内部案例库
- 结合公司知识库使用
- 定制化行业案例搜索

---

## 🔄 持续改进

### 反馈收集
- 记录哪些类型的问题难以找到案例
- 收集用户推荐的优质数据源
- 统计最常用的搜索关键词

### 定期更新
- 每季度更新推荐数据源列表
- 根据反馈优化搜索模板
- 扩充内置案例库

---

## 📚 参考资源

### 数据库访问指南
- [GDELT使用教程](https://blog.gdeltproject.org/)
- [Wikipedia API文档](https://www.mediawiki.org/wiki/API:Main_page)
- [Google Scholar搜索技巧](https://scholar.google.com/intl/en/scholar/help.html)

### 案例研究方法
- 《案例研究方法》- Robert K. Yin
- 《哈佛商学院案例教学法》
- 《历史比较研究方法》

---

**版本**：v1.0
**更新日期**：2026-02-09
**下一步**：创建配套文档并更新SKILL.md
