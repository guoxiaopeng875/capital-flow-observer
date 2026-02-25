# 资本三流观测系统 - 实施计划

> 基于 Superpowers 方法论生成的详细实施计划

---

## 一、设计概要（Brainstorming）

### 核心问题
如何构建一个实时、准确、易用的资本流动观测系统，帮助决策者了解"钱去哪了、流了多少、流得多快"？

### 设计目标
1. **实时性** - 数据延迟 < 5分钟
2. **准确性** - 多源数据交叉验证
3. **易用性** - 非技术人员也能看懂
4. **可扩展** - 模块化设计，方便添加新数据源

### 技术约束
- 无付费数据源预算（使用公开数据）
- 单机部署（非分布式）
- Python 优先（易于维护）

---

## 二、技术选型（Technical Decisions）

### 2.1 数据采集层

| 模块 | 技术选型 | 理由 |
|------|---------|------|
| HTTP 请求 | `httpx` | 异步支持，比 requests 快 |
| 数据解析 | `akshare` | 开源，覆盖国内金融数据 |
| 定时调度 | `APScheduler` | 轻量级，适合单机 |
| 数据缓存 | `Redis` (可选) | 高频访问场景 |

**数据源优先级：**
```python
PRIORITY_1 = [
    "北向资金（东方财富）",      # 最重要，实时更新
    "融资融券（沪深交易所）",
    "主力资金（东方财富）"
]

PRIORITY_2 = [
    "M2/社融（央行）",           # 月度数据
    "外汇储备（外管局）",
    "美元指数（Investing.com）"
]

PRIORITY_3 = [
    "房产数据（统计局）",        # 低频数据
    "FDI（商务部）"
]
```

### 2.2 数据存储层

| 场景 | 技术 | 理由 |
|------|------|------|
| 时序数据 | `SQLite` + 时间索引 | 轻量级，单文件，易备份 |
| 原始数据 | `Parquet` 文件 | 列式存储，压缩率高 |
| 配置数据 | `YAML` 文件 | 人类可读 |

**数据库 Schema：**
```sql
-- 北向资金表
CREATE TABLE north_flow (
    date TEXT PRIMARY KEY,
    sh_flow REAL,        -- 沪股通（亿元）
    sz_flow REAL,        -- 深股通（亿元）
    total_flow REAL,     -- 合计（亿元）
    cumulative REAL,     -- 累计（亿元）
    updated_at TEXT
);

-- 创建索引
CREATE INDEX idx_north_flow_date ON north_flow(date DESC);

-- 融资融券表
CREATE TABLE margin_balance (
    date TEXT PRIMARY KEY,
    financing REAL,      -- 融资余额（亿元）
    securities REAL,     -- 融券余额（亿元）
    total REAL,          -- 合计（亿元）
    updated_at TEXT
);

-- 综合指标表
CREATE TABLE flow_metrics (
    date TEXT PRIMARY KEY,
    flow_index REAL,     -- 流向指数 (-100~+100)
    volume_index REAL,   -- 流量指数
    velocity_index REAL, -- 流速指数
    cfci REAL,           -- 综合指数
    updated_at TEXT
);
```

### 2.3 计算引擎层

**核心算法设计：**

```python
class FlowCalculator:
    """三流计算引擎"""
    
    def calculate_flow_direction(self, data: pd.DataFrame) -> float:
        """
        计算流向指数
        范围: -100 (全部流出) ~ +100 (全部流入)
        """
        weights = {
            'north_flow': 0.35,     # 北向资金权重最高
            'margin_flow': 0.25,    # 融资余额变化
            'main_flow': 0.25,      # 主力资金
            'fx_flow': 0.15         # 外汇变化（代理）
        }
        
        # 归一化到 [-100, +100]
        flow_index = sum(
            self._normalize(data[key]) * weight
            for key, weight in weights.items()
        )
        
        return flow_index
    
    def calculate_flow_volume(self, data: pd.DataFrame) -> float:
        """
        计算流量指数
        基于成交额、融资融券规模等
        """
        # 相对于历史均值的位置
        volume_score = (
            data['turnover'] / data['turnover_ma20'] * 30 +
            data['margin_balance'] / data['margin_ma20'] * 30 +
            data['north_total'] / data['north_ma20'] * 40
        )
        
        return min(100, volume_score)
    
    def calculate_flow_velocity(self, data: pd.DataFrame) -> float:
        """
        计算流速指数
        基于换手率、资金周转速度
        """
        # 波动率越大，流速越快
        volatility = data['flow'].pct_change().std()
        turnover_rate = data['turnover'] / data['market_cap']
        
        velocity = (
            volatility * 50 +
            turnover_rate * 50
        )
        
        return min(100, velocity * 100)
    
    def _normalize(self, series: pd.Series) -> float:
        """归一化到 [-100, +100]"""
        mean = series.mean()
        std = series.std()
        
        if std == 0:
            return 0
        
        z_score = (series.iloc[-1] - mean) / std
        return max(-100, min(100, z_score * 25))  # 3σ 映射到 ±75
```

### 2.4 可视化层

| 组件 | 技术选型 | 理由 |
|------|---------|------|
| Web 框架 | `Streamlit` | 快速开发，无需前端知识 |
| 图表库 | `Plotly` | 交互式，支持动态更新 |
| 布局 | `st.columns` | 响应式布局 |
| 样式 | 自定义 CSS | 美化界面 |

**仪表板布局：**
```
┌─────────────────────────────────────────────────────┐
│  Header: 标题 + 最后更新时间                           │
├─────────────────────────────────────────────────────┤
│  Row 1: 三个核心指标卡片                                │
│  [流向指数] [流量规模] [流速指数]                       │
├─────────────────────────────────────────────────────┤
│  Row 2: 主图表区                                       │
│  [左侧: 30日趋势图] [右侧: 市场热力图]                  │
├─────────────────────────────────────────────────────┤
│  Row 3: 详细数据表格                                   │
│  [分市场资金流向明细]                                  │
├─────────────────────────────────────────────────────┤
│  Row 4: 预警区域                                       │
│  [异常信号提示]                                        │
└─────────────────────────────────────────────────────┘
```

---

## 三、MVP 开发计划（TDD Approach）

### Phase 1: 基础设施（Week 1）

#### Task 1.1: 项目初始化
```bash
# 创建项目结构
capital-flow-observer/
├── src/
│   ├── __init__.py
│   ├── collectors/      # 数据采集
│   ├── calculators/     # 计算引擎
│   ├── storage/         # 数据存储
│   └── visualizers/     # 可视化
├── tests/               # 测试
├── data/                # 数据目录
├── config/              # 配置文件
├── requirements.txt
└── README.md
```

**验收标准：**
- [ ] 项目结构创建完成
- [ ] requirements.txt 包含所有依赖
- [ ] 基础测试框架搭建

#### Task 1.2: 数据库设计与初始化
```python
# tests/test_storage.py
def test_database_initialization():
    """测试数据库初始化"""
    db = FlowDatabase(':memory:')
    assert db.is_initialized()
    
def test_insert_north_flow():
    """测试插入北向资金数据"""
    db = FlowDatabase(':memory:')
    db.insert_north_flow('2026-02-25', 85.2, 63.1, 148.3)
    result = db.get_north_flow('2026-02-25')
    assert result['total_flow'] == 148.3
```

**验收标准：**
- [ ] 数据库 Schema 创建成功
- [ ] CRUD 操作测试通过
- [ ] 索引优化完成

#### Task 1.3: 数据采集基础框架
```python
# tests/test_collectors.py
def test_collector_base_class():
    """测试采集器基类"""
    collector = BaseCollector()
    assert collector.retry_count == 3
    assert collector.timeout == 30

def test_north_flow_collector():
    """测试北向资金采集"""
    collector = NorthFlowCollector()
    data = collector.fetch(days=5)
    assert len(data) == 5
    assert 'date' in data.columns
    assert 'total_flow' in data.columns
```

**验收标准：**
- [ ] 采集器基类实现
- [ ] 错误处理机制
- [ ] 数据验证逻辑

---

### Phase 2: 核心功能（Week 2）

#### Task 2.1: 北向资金采集
```python
# RED: 先写失败的测试
def test_fetch_north_flow_from_eastmoney():
    """测试从东方财富获取北向资金"""
    collector = NorthFlowCollector()
    data = collector.fetch_from_eastmoney()
    
    assert not data.empty
    assert data['total_flow'].iloc[0] != 0
    
# GREEN: 实现功能
class NorthFlowCollector(BaseCollector):
    def fetch_from_eastmoney(self) -> pd.DataFrame:
        url = "http://push2.eastmoney.com/api/qt/stock/fflow/kline/get"
        params = {
            "lmt": 30,
            "klt": 101,  # 日线
            "secid": "1.000001",  # 上证指数
            "fields1": "f1,f2,f3,f7",
            "fields2": "f51,f52,f53,f54,f55,f56"
        }
        
        response = self._request(url, params)
        return self._parse_response(response)
```

**验收标准：**
- [ ] 能成功获取近30日数据
- [ ] 数据格式正确
- [ ] 异常情况处理

#### Task 2.2: 指标计算引擎
```python
# RED: 测试先行
def test_flow_direction_calculation():
    """测试流向指数计算"""
    calculator = FlowCalculator()
    
    # 模拟流入数据
    data = create_mock_data(flow_positive=True)
    index = calculator.calculate_flow_direction(data)
    assert index > 0
    assert index <= 100
    
    # 模拟流出数据
    data = create_mock_data(flow_positive=False)
    index = calculator.calculate_flow_direction(data)
    assert index < 0
    assert index >= -100

# GREEN: 实现算法
# REFACTOR: 优化性能
```

**验收标准：**
- [ ] 三个核心指标计算正确
- [ ] 边界情况处理
- [ ] 性能优化完成

#### Task 2.3: Streamlit 仪表板
```python
# tests/test_dashboard.py
def test_dashboard_renders():
    """测试仪表板渲染"""
    from streamlit.testing.v1 import AppTest
    
    at = AppTest.from_file("src/visualizers/dashboard.py")
    at.run()
    
    assert not at.exception
    assert at.title == "资本三流观测系统"
```

**验收标准：**
- [ ] 仪表板启动成功
- [ ] 三个指标卡片显示
- [ ] 图表交互正常

---

### Phase 3: 集成与优化（Week 3）

#### Task 3.1: 定时调度
```python
# config/scheduler.py
SCHEDULE_CONFIG = {
    'north_flow': {
        'trigger': 'cron',
        'hour': '16',  # 收盘后
        'minute': '5',
        'timezone': 'Asia/Shanghai'
    },
    'margin_balance': {
        'trigger': 'cron',
        'hour': '9',
        'minute': '30'
    },
    'metrics_calculation': {
        'trigger': 'cron',
        'hour': '16',
        'minute': '10'
    }
}
```

**验收标准：**
- [ ] 定时任务配置完成
- [ ] 任务执行日志
- [ ] 失败重试机制

#### Task 3.2: 预警系统
```python
# tests/test_alerts.py
def test_capital_outflow_alert():
    """测试资金流出预警"""
    alert_engine = AlertEngine()
    
    # 模拟连续5日流出
    metrics = create_mock_metrics(flow_index=-65, days=5)
    alerts = alert_engine.check(metrics)
    
    assert len(alerts) > 0
    assert alerts[0]['level'] == 'WARNING'
    assert '流出' in alerts[0]['message']
```

**验收标准：**
- [ ] 预警规则配置
- [ ] 预警触发准确
- [ ] 通知机制（可选）

#### Task 3.3: 性能优化
- 数据库查询优化（索引、批量插入）
- 缓存策略（Redis 可选）
- 前端懒加载

**验收标准：**
- [ ] 页面加载 < 2秒
- [ ] 数据查询 < 500ms
- [ ] 内存占用 < 500MB

---

## 四、开发工作流（Superpowers Style）

### 4.1 每日工作流
```
Morning:
  1. 拉取最新代码
  2. 运行测试: pytest tests/
  3. 查看昨日任务完成情况

Development:
  1. 选择一个 Task
  2. 编写失败的测试（RED）
  3. 实现最小代码使测试通过（GREEN）
  4. 重构优化（REFACTOR）
  5. 提交代码

End of Day:
  1. 运行完整测试套件
  2. 更新文档
  3. 提交进度报告
```

### 4.2 Git 工作流
```bash
# 功能分支
git checkout -b feature/north-flow-collector

# 频繁提交
git add .
git commit -m "feat: add north flow collector base"

# 测试通过后合并
pytest tests/ && git checkout main && git merge feature/north-flow-collector
```

### 4.3 代码审查清单
- [ ] 所有测试通过
- [ ] 代码风格符合 PEP 8
- [ ] 文档字符串完整
- [ ] 无硬编码配置
- [ ] 错误处理完善

---

## 五、风险与缓解（Risk Management）

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| 数据源失效 | 中 | 高 | 多源备份、本地缓存 |
| API 限流 | 中 | 中 | 请求间隔、代理池 |
| 计算误差 | 低 | 高 | 多算法交叉验证 |
| 性能瓶颈 | 中 | 中 | 异步处理、数据库优化 |

---

## 六、下一步行动（Immediate Actions）

### 本周必须完成：
1. ✅ 项目结构创建
2. ✅ 数据库 Schema 定义
3. ⬜ 北向资金采集器实现
4. ⬜ 基础测试框架

### 下周计划：
1. 完成三个核心指标计算
2. Streamlit 仪表板 MVP
3. 第一个可用版本发布

---

*生成时间: 2026-02-25*
*方法论: Superpowers TDD Workflow*
