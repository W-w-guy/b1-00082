# 验收说明（ACCEPTANCE）

订单编号：8361 · 题号 #00082 · 企业官网 · Visual Coding 网站开发 · 困难

【验收证据（四元组）】

AC1 原文：一道完整的「企业官网·Visual Coding 网站开发·困难」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库。
判定方式：一道完整的「企业官网·Visual Coding 网站开发·困难」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库。 —— 对交付目录做清单断言：brief.md ≥800 字（R1→R3 三轮、11 条功能点 F01~F11）；data.json 24 条 × 6 字段 code/name/f1/f2/price_fen/on_sale；rubric.md 24 条 Q-01..Q-24；reference/ 四文件非空；wireframes/ 三张 PNG ≥5KB；文本交付文件纯 LF（V35）。路径一：verify 直接读磁盘（V01~V05、V35）；路径二：换数据源——另走 pytest tests/test_b1.py 从磁盘独立核对四部分与 24 条（test_brief_three_rounds_and_14_points / test_data_parts_4_12_8）。压边界：brief.md 下界 800 字（799 判红）、rubric 恰 24 行、data 恰 24 条、单张 PNG 下界 5120 字节、含 CR 字节的文件数恰为 0。反向对照：删掉 rubric.md 必须 V03 变红、data.json 删一个字段必须 V02 变红；反证：注入 I01/I02 必须让 verify 变红。逐对象：brief/data/rubric/reference/wireframes 五类逐个打印字数、条数、字节数。
复核命令：python tools/verify.py    # 35 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC1] V01 brief.md 存在且 ≥800 字 | brief.md=1357 字
[PASS] [AC1] V02 data.json 24 条 × 6 字段 | rows=24 fields=code,f1,f2,name,on_sale,price_fen
[PASS] [AC1] V03 rubric.md 24 条（Q-01..Q-24） | rows=24 first=Q-01 last=Q-24
[PASS] [AC1] V04 参考成品 4 文件存在且非空 | index.html=3281B styles.css=1733B app.js=10847B i18n.js=5852B
[PASS] [AC1] V05 3 张线框 PNG 存在且 ≥5KB | wf_home.png=24599B wf_products.png=18669B wf_inquiry.png=15235B
[PASS] [AC1] V35 文本交付文件纯 LF（无 CR 字节） | 含 CR 文件=[] 共 0 个

AC2 原文：参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准。
判定方式：参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准。 —— 把包复制到全新临时目录起 http 服务（python3 标准库），Playwright 真开浏览器：http=200 首屏渲染、外网请求 0（只 127.0.0.1）、console 报错 0、375px 无横向滚动（scrollWidth ≤ 375）、可交互 ≤2000ms；再把 brief.md 的 11 条功能点逐条真点一遍：F01 两维筛选、F02 排序、F03 双语、F04 URL 同步、F05 分页、F06 下架禁选、F07 表单校验、F08 回执号、F09 空态、F10 回车搜索、F11 焦点顺序。路径一：浏览器 DOM 读数（行数、价格、disabled、location.search）；路径二：换数据源——用 data.json 独立过滤算出期望值（磁盘依据）再与 DOM 逐项比对。压边界：视口 375px 下界、scrollWidth ≤ 375、可交互 2000ms 上界、每页 8 条恰 3 页、10 位手机号被拒而 11 位通过。反向对照：变异 M01~M05（两维筛选失效 / 升序改降序 / 每页 8 改 12 / 下架不禁选 / 手机号 11 改 10 位）每处必须让对应 V 变红。逐个：11 条功能点逐条真点并逐对象打印读数。
复核命令：python tools/verify.py    # 35 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC2] V06 全新目录 http=200 并渲染出表格 | http=200 rows=8 fresh_dir=yes
[PASS] [AC2] V07 外网请求数 = 0 | requests=5 hosts=['127.0.0.1:54287'] external=0
[PASS] [AC2] V08 console 报错数 = 0 | console_errors=0
[PASS] [AC2] V09 375px 无横向滚动 | scrollWidth=375 <= 375
[PASS] [AC2] V10 首屏可交互 ≤ 2000 ms | interactive_ms=338
[PASS] [AC2] V21 F11 焦点顺序 Tab 前 5 站 | tab=['skip', 'navHome', 'navProducts', 'navInquiry', 'langBtn']
[PASS] [AC2] V11 F01 两维筛选 行数=匹配数 | f1=一体式→5行(期望5) count='共 5 条（全部 24 条）' | f1+f2=120kW→1行(期望1)
[PASS] [AC2] V12 F02 排序 首行=最小/最大价格 | price_asc首行=8.00(期望8.00) price_desc首行=97.78(期望97.78)
[PASS] [AC2] V15 F05 分页 第1页8行→第2页8行 | p1=第 1/3 页 rows=8 → p2=第 2/3 页 rows=8
[PASS] [AC2] V16 F06 下架禁选 按钮 disabled 且已停售 | soldout_rows=[['EV-9-104', True, '已停售']]
[PASS] [AC2] V13 F03 双语 点语言后 h1 变英文 | h1_zh='新能源汽车充电设备整体解决方案' → h1_en='Total solutions for 新能源汽车充电设备' lang=en
[PASS] [AC2] V14 F04 URL 同步 刷新后筛选不丢 | url含f1=True reload sel1=一体式 rows=5→5
[PASS] [AC2] V17 F07 表单校验 10 位手机号被拒 | formErr='请填写 11 位手机号' receipt_hidden=True
[PASS] [AC2] V18 F08 回执号 合法提交后出现 RCPT-20260302- | receipt='回执号：RCPT-20260302-0001（已收到您的询价，我们将尽快联系您）' hidden=False
[PASS] [AC2] V19 F09 空态 无匹配时 #empty 可见 #tbl 隐藏 | 组合 交流慢充+240kW → rows=0 empty可见=True tbl隐藏=True
[PASS] [AC2] V20 F10 回车搜索 输入不触发 回车才筛 | 输入后 rows=8(未变) 回车后 rows=1

AC3 原文：rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件。
判定方式：rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件。 —— 解析 rubric.md 表格 24 行 × 5 列（编号/类型/阈值/判定方法/是或否）：视觉 6、功能 12、定量 6；阈值列每条含数字；是否列只允许 是 或 否；判定方法列非空。路径一：按行列解析 rubric.md（V22~V26、V28）；路径二：换数据源——另用正则从 rubric.md 原文按「| 视觉 |」等独立重数三类条目（V27），与解析结果逐条相等。压边界：恰 24 行、恰 6/12/6 条、阈值列须含数字（无数字即红）、是否列只允许两个值。反向对照：删掉 rubric.md 必须 V03/V22 变红（注入 I01）。逐个：24 条 Q-01..Q-24 逐条打印编号与类型分布。
复核命令：python tools/verify.py    # 35 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC3] V22 rubric 24 行 × 5 列可解析 | rows=24 cols=[5]
[PASS] [AC3] V23 类型分布 视觉6/功能12/定量6 | 分布={'视觉': 6, '功能': 12, '定量': 6}
[PASS] [AC3] V24 阈值列全部非空 | 阈值空=0 条 []
[PASS] [AC3] V25 是否列只有 是 或 否 | 异常=0 条 []
[PASS] [AC3] V26 阈值列每条含数字 | 无数字=0 条 []
[PASS] [AC3] V27 另一段正则独立重数与解析一致 | 正则 视觉=6 功能=12 定量=6 合计=24
[PASS] [AC3] V28 判定方法列全部非空 | 判定方法空=0 条 []

AC4 原文：附素材来源与授权说明（覆盖训练并允许改写）。
判定方式：附素材来源与授权说明（覆盖训练并允许改写）。 —— SOURCES.md 逐条列 4 个素材（data.json + 3 张线框 PNG），每条含 训练 与 改写 两词；对 4 个文件重算 sha256 与 SOURCES.md 里记的 sha256 逐位比对（V29/V30/V31）。路径一：重算磁盘文件 sha256 与文档记录比对（V31）；路径二：换数据源——正则扫 SOURCES.md/brief.md/README.md/BUILD.md 的外链（V32），除 127.0.0.1 本机地址外必须为 0。压边界：素材恰 4 个、sha256 须 64 位十六进制逐位相等、外部链接数下界 0。反向对照：改 SOURCES.md 一位 sha256 必须 V31 变红（注入 I03）；删掉一张线框 PNG 必须 V05 变红（I04）。逐个：4 个素材逐个打印 sha256 与缺失列表。
复核命令：python tools/verify.py    # 35 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC4] V29 SOURCES.md 列全 4 个素材 | 缺失=[]
[PASS] [AC4] V30 每条素材含 训练 与 改写 | 素材行数=4 均含训练+改写
[PASS] [AC4] V31 sha256 与盘上文件逐位一致 | 不一致=[]
[PASS] [AC4] V32 无外链/第三方素材 | 链接=2（其中本机 2 不计）外部=0 []

AC5 原文：属指定场景与题型，不与其他单重复。
判定方式：属指定场景与题型，不与其他单重复。 —— metadata.json 断言 code=%(code)s（五位前导零原样）、scene=企业官网、type=Visual Coding 网站开发、rubric_count=24（V33）；本单选关键词集合与 neighbors.json 里其余各单的关键词集合求交集，必须为空（V34）。路径一：读 metadata.json 的 code/scene/type/rubric_count 逐字段断言；路径二：换数据源——读 neighbors.json 这份独立文件逐单求关键词交集。压边界：keywords 数 ≥3、交集恰为 0（一个相同词即红）。反向对照：把关键词改成与相邻单同词必须 V34 变红。逐个：逐单打印关键词交集结果与题号，逐对象核对不与他单重复。
复核命令：python tools/verify.py    # 35 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC5] V33 metadata 场景/题型/题号/24条 | code=00082 scene=企业官网 type=Visual Coding 网站开发 rubric_count=24
[PASS] [AC5] V34 与相邻单选题选题词交集=0 | keywords=6 个 交集={}

