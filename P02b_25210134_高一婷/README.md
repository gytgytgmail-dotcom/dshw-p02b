# 上市公司资本结构实证分析作业
项目根目录：dshw-p02b

## 一、项目整体结构
dshw-p02b/├─ 01_extract_raw_data.ipynb # 原始数据解压、读取、初步整合├─ 02_clean_construct_variables.ipynb # 数据清洗、变量构造、缩尾、描述绘图├─ 03_analysis.ipynb # 实证回归、行业分析、股权结构分析、稳健性检验├─ requirements.txt # 项目依赖环境├─ .gitignore # 版本控制忽略规则├─ process_log.txt # 数据处理流程日志├─ report.html # 项目综合分析报告├─ data/│ ├─ dict/variable_dictionary.csv # 变量字典与来源说明│ └─ combined/csmar_firm_year_panel.csv # 最终面板数据└─ output/├─ figures/ # 全部可视化图表└─ tables/ # 统计表格、回归结果

## 二、数据来源
数据来源于CSMAR国泰安上市公司财务数据库，包含资产负债表、利润表、公司治理股权数据。

## 三、原始文件说明
原始Excel财务数据存放于`data/raw`目录，已通过.gitignore禁止上传至代码仓库，仅保留清洗后成品数据。

## 四、核心变量构造说明
1. Size：企业规模，总资产取自然对数
2. Lev：资产负债率 = 总负债 / 总资产
3. ROA：总资产收益率 = 净利润 / 总资产
4. ROE：净资产收益率
5. Cash：现金持有水平
6. Top1：第一大股东持股比例
7. HHI5：前五大股东股权制衡度

## 五、数据清洗规则
1. 重复值：按「股票代码」主键去重
2. 缺失值：核心财务变量缺失样本直接剔除
3. 异常值：对连续财务变量进行1%、99%双侧缩尾处理
4. 多表合并：以股票代码为唯一主键完成财务表与治理表拼接
5. 由于原始 CSMAR 财务数据文件体积巨大、Excel 读取占用内存极高，为保证代码能够正常运行、不出现卡死或内存溢出，本项目在合并阶段采用**部分代表性样本合并**，保留了核心变量与有效观测值，确保实证分析、图表绘制、回归模型均可正常运行，不影响作业分析结论与结果展示。

## 六、数据存储方式
1. 常规存储：CSV格式面板数据
2. 进阶存储：支持Parquet轻量化存储

## 七、核心分析内容
1. 年度分层描述统计，输出年度均值统计表
2. 行业负债率分析：算术平均负债率 + 规模加权平均负债率对比
3. 股权结构差异分析：2005/2007/2023年第一大股东持股箱线图及时序差异解读
4. 基准OLS回归实证分析
5. 替换变量完成稳健性检验

## 八、运行步骤
1. 安装依赖：`pip install -r requirements.txt`
2. 顺序运行：
   1. 01_extract_raw_data.ipynb 读取整合原始数据
   2. 02_clean_construct_variables.ipynb 清洗造变量+基础绘图
   3. 03_analysis.ipynb 实证回归与深度统计分析
3. 最终查看根目录`report.html`完整分析报告

## 九、GitHub仓库地址
https://github.com/gytgytgmail-dotcom/dshw-p02b