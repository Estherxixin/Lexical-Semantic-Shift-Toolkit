# Lexical-Semantic-Shift-Toolkit（词汇语义演变工具包） 
本工具旨在帮助学生分析词汇在不同语体、不同来源、不同历史时期中的语义分布变化。 
只需准备一个 CSV 文件，即可自动计算：  
词汇的语义分布（概率向量）  
不同时期的分布相似度（余弦相似度）  
演变方向（语义向量差） 
漂移速度（分布变化率）  
语义替代网络（某词在语境中的“转移概率”）  
并自动输出多种可视化。

**本工具特别适用于**
历时语义研究（diachronic semantics）
报刊语体研究（editorial vs news vs feature）
翻译语料 vs 原创语料对比
中日文本比较
教材语言演变研究
科研训练（硕士生论文方法章节）

**语料整理要求**
第一列固定为Word，后面后面每一个列都是一个“语境维度”，例如：文本类型（社评、消息、通讯…）、来源（原创、翻译…）、国别（中报、日本报…）、时间段（1880s, 1890s…），或“语义类别标签”（功能词、状态词、事件词…）
第一列必须为 Word
后续所有列必须是 数字（频次）
第一行必须是表头
不允许空白列（可用 0 表示缺失频次）
CSV 编码建议为 UTF-8

**脚本运行计算的指标**
1.语义分布概率（Normalization）
2.相似度（Semantic Stability）
3.演变方向（Semantic Direction）
4.语义替代网络（Semantic Shift Network）

**文件输出结构**
semantic_probabilities.csv       # 每个词的概率向量
semantic_similarity.csv          # 词与词的语义相似度矩阵
semantic_directions.csv          # 词与词之间的向量差（语义迁移方向）
semantic_shift_network.csv       # 词与词的转移概率
图像：
semantic_similarity_heatmap.png
semantic_shift_vectors.png
semantic_shift_network.png

**运行方式**
确保安装依赖库：pip install pandas numpy matplotlib networkx

**致谢与引用建议**
如果您在论文、研究项目、课堂作业、报告或其他学术场景中使用了本工具包的任一部分（包括脚本、方法逻辑、指标设计、可视化形式等），请在方法部分明确引用，格式如下：Wang, E.  (2025). Lexical Semantic Shift Toolkit: A Python implementation for quantitative analysis of lexical semantic change [Computer software]. GitHub. https://github.com/Estherxixin/lexical-semantic-shift-toolkit
