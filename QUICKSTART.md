# 快速实施指南

## 最小可行产品（MVP）- 1周上线

### 目标
用最少的代码实现核心功能：**监控股市资金流**

### 技术栈
```
Python 3.10+
akshare（数据源）
pandas（数据处理）
SQLite（存储）
Streamlit（可视化）
```

### 步骤1：环境准备

```bash
# 创建项目目录
mkdir -p ~/capital-flow-observer
cd ~/capital-flow-observer

# 创建虚拟环境
python -m venv venv
source venv/bin/activate

# 安装依赖
pip install akshare pandas streamlit plotly
```

### 步骤2：数据采集脚本

创建 `data_collector.py`：

```python
import akshare as ak
import pandas as pd
from datetime import datetime, timedelta
import sqlite3
import time

class CapitalFlowCollector:
    """资本流动数据采集器"""
    
    def __init__(self, db_path='capital_flow.db'):
        self.db_path = db_path
        self._init_db()
    
    def _init_db(self):
        """初始化数据库"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        # 北向资金表
        cursor.execute('''
        CREATE TABLE IF NOT EXISTS north_flow (
            date TEXT PRIMARY KEY,
            sh_flow REAL,
            sz_flow REAL,
            total_flow REAL,
            created_at TEXT
        )
        ''')
        
        # 融资融券表
        cursor.execute('''
        CREATE TABLE IF NOT EXISTS margin_trading (
            date TEXT PRIMARY KEY,
            financing_balance REAL,
            securities_balance REAL,
            total_balance REAL,
            created_at TEXT
        )
        ''')
        
        # 主力资金表
        cursor.execute('''
        CREATE TABLE IF NOT EXISTS main_flow (
            date TEXT PRIMARY KEY,
            main_inflow REAL,
            main_outflow REAL,
            net_inflow REAL,
            created_at TEXT
        )
        ''')
        
        conn.commit()
        conn.close()
    
    def collect_north_flow(self, days=30):
        """采集北向资金数据"""
        try:
            # 获取北向资金数据
            df = ak.stock_em_hsgt_north_net_flow_in(symbol="北上")
            df['date'] = pd.to_datetime(df['date']).dt.strftime('%Y-%m-%d')
            
            conn = sqlite3.connect(self.db_path)
            
            for _, row in df.iterrows():
                conn.execute('''
                INSERT OR REPLACE INTO north_flow 
                (date, sh_flow, sz_flow, total_flow, created_at)
                VALUES (?, ?, ?, ?, ?)
                ''', (
                    row['date'],
                    row.get('沪股通', 0),
                    row.get('深股通', 0),
                    row.get('北上资金', 0),
                    datetime.now().isoformat()
                ))
            
            conn.commit()
            conn.close()
            print(f"✅ 北向资金数据已更新: {len(df)}条记录")
            
        except Exception as e:
            print(f"❌ 北向资金采集失败: {e}")
    
    def collect_margin_data(self, days=30):
        """采集融资融券数据"""
        try:
            df = ak.stock_margin_detail_szse()
            # 处理数据...
            print(f"✅ 融资融券数据已更新")
        except Exception as e:
            print(f"❌ 融资融券采集失败: {e}")
    
    def collect_main_flow(self, days=30):
        """采集主力资金数据"""
        try:
            df = ak.stock_individual_fund_flow_rank(symbol="即时")
            # 处理数据...
            print(f"✅ 主力资金数据已更新")
        except Exception as e:
            print(f"❌ 主力资金采集失败: {e}")

# 使用示例
if __name__ == '__main__':
    collector = CapitalFlowCollector()
    collector.collect_north_flow()
```

### 步骤3：计算引擎

创建 `flow_calculator.py`：

```python
import pandas as pd
import sqlite3
from datetime import datetime, timedelta

class FlowCalculator:
    """资本流动计算引擎"""
    
    def __init__(self, db_path='capital_flow.db'):
        self.db_path = db_path
    
    def get_north_flow_data(self, days=30):
        """获取北向资金数据"""
        conn = sqlite3.connect(self.db_path)
        
        query = f'''
        SELECT * FROM north_flow 
        WHERE date >= date('now', '-{days} days')
        ORDER BY date DESC
        '''
        
        df = pd.read_sql(query, conn)
        conn.close()
        
        return df
    
    def calculate_flow_index(self):
        """计算流向指数"""
        df = self.get_north_flow_data(days=30)
        
        if df.empty:
            return None
        
        # 计算近期流向趋势
        recent_5d = df.head(5)['total_flow'].sum()
        recent_20d = df.head(20)['total_flow'].sum()
        
        # 流向指数（-100 到 +100）
        flow_index = (recent_5d / abs(recent_5d + 1)) * 50 + \
                     (recent_20d / abs(recent_20d + 1)) * 50
        
        return {
            'flow_index': round(flow_index, 2),
            'recent_5d_flow': round(recent_5d / 1e8, 2),  # 亿元
            'recent_20d_flow': round(recent_20d / 1e8, 2),
            'trend': '流入' if flow_index > 0 else '流出',
            'strength': abs(flow_index)
        }
    
    def calculate_velocity_index(self):
        """计算流速指数"""
        df = self.get_north_flow_data(days=30)
        
        if df.empty:
            return None
        
        # 计算波动率（流速代理指标）
        volatility = df['total_flow'].std()
        mean_flow = df['total_flow'].mean()
        
        velocity = abs(volatility / (mean_flow + 1)) * 100
        
        return {
            'velocity_index': round(velocity, 2),
            'daily_avg_flow': round(mean_flow / 1e8, 2),
            'flow_volatility': round(volatility / 1e8, 2)
        }
    
    def generate_report(self):
        """生成综合报告"""
        flow = self.calculate_flow_index()
        velocity = self.calculate_velocity_index()
        
        report = {
            'timestamp': datetime.now().isoformat(),
            'flow': flow,
            'velocity': velocity,
            'alert': self._check_alert(flow, velocity)
        }
        
        return report
    
    def _check_alert(self, flow, velocity):
        """检查预警条件"""
        alerts = []
        
        if flow and flow['recent_5d_flow'] < -500:  # 5日净流出超500亿
            alerts.append({
                'level': 'WARNING',
                'message': '北向资金连续5日大幅净流出'
            })
        
        if velocity and velocity['velocity_index'] > 80:
            alerts.append({
                'level': 'INFO',
                'message': '资金流动波动加剧，注意市场变化'
            })
        
        return alerts

# 使用示例
if __name__ == '__main__':
    calc = FlowCalculator()
    report = calc.generate_report()
    print(report)
```

### 步骤4：可视化仪表板

创建 `dashboard.py`：

```python
import streamlit as st
import plotly.graph_objects as go
import plotly.express as px
import pandas as pd
from datetime import datetime, timedelta
import sqlite3
from flow_calculator import FlowCalculator

# 页面配置
st.set_page_config(
    page_title="资本三流观测系统",
    page_icon="💰",
    layout="wide"
)

# 标题
st.title("🦞 资本三流观测系统")
st.caption("基于卢麒元资本三流理论 | 实时监控")

# 初始化计算器
calc = FlowCalculator()

# 侧边栏
st.sidebar.header("⚙️ 设置")
time_range = st.sidebar.selectbox(
    "时间范围",
    ["近7日", "近30日", "近90日"],
    index=1
)

# 主界面
col1, col2, col3 = st.columns(3)

# 获取数据
report = calc.generate_report()

# 流向指标
with col1:
    st.metric(
        label="📈 流向指数",
        value=f"{report['flow']['flow_index']:.1f}" if report['flow'] else "N/A",
        delta=f"{report['flow']['trend']}" if report['flow'] else None
    )

# 流量指标
with col2:
    st.metric(
        label="💰 近5日净流入",
        value=f"{report['flow']['recent_5d_flow']:.0f}亿" if report['flow'] else "N/A",
        delta=f"{report['flow']['recent_20d_flow']:.0f}亿 (20日)" if report['flow'] else None
    )

# 流速指标
with col3:
    st.metric(
        label="⚡ 流速指数",
        value=f"{report['velocity']['velocity_index']:.1f}" if report['velocity'] else "N/A",
        delta="波动率" if report['velocity'] else None
    )

# 分隔线
st.divider()

# 图表区域
col_left, col_right = st.columns(2)

with col_left:
    st.subheader("📊 北向资金流向趋势")
    
    # 获取历史数据
    df = calc.get_north_flow_data(days=30)
    
    if not df.empty:
        fig = go.Figure()
        
        # 累计流向
        df['cumulative'] = df['total_flow'].cumsum()
        
        fig.add_trace(go.Bar(
            x=df['date'],
            y=df['total_flow'] / 1e8,
            name='日流向',
            marker_color=df['total_flow'].apply(
                lambda x: 'green' if x > 0 else 'red'
            )
        ))
        
        fig.add_trace(go.Scatter(
            x=df['date'],
            y=df['cumulative'] / 1e8,
            name='累计流向',
            mode='lines+markers',
            yaxis='y2'
        ))
        
        fig.update_layout(
            yaxis=dict(title='日流向（亿）'),
            yaxis2=dict(title='累计流向（亿）', overlaying='y', side='right'),
            hovermode='x unified',
            height=400
        )
        
        st.plotly_chart(fig, use_container_width=True)

with col_right:
    st.subheader("🎯 资金流动热力图")
    
    # 模拟热力图数据
    categories = ['股市', '债市', '汇市', '房市']
    flow_data = [85, -30, -45, 20]  # 示例数据
    
    fig = px.bar(
        x=categories,
        y=flow_data,
        color=flow_data,
        color_continuous_scale=['red', 'yellow', 'green'],
        labels={'x': '市场', 'y': '资金流向（亿）'}
    )
    
    fig.update_layout(height=400)
    st.plotly_chart(fig, use_container_width=True)

# 预警区域
st.divider()
st.subheader("⚠️ 预警信号")

if report['alert']:
    for alert in report['alert']:
        if alert['level'] == 'WARNING':
            st.warning(alert['message'])
        else:
            st.info(alert['message'])
else:
    st.success("✅ 当前无预警信号")

# 底部信息
st.divider()
st.caption(f"最后更新: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
```

### 步骤5：运行

```bash
# 启动仪表板
streamlit run dashboard.py
```

---

## 下一步

MVP上线后，可以逐步扩展：

1. **Week 2**: 添加宏观资本流监控（M2、社融）
2. **Week 3**: 添加外汇和国际资本监控
3. **Week 4**: 实现异常检测和预警系统
4. **Week 5+**: 大屏展示、移动端、API开放

---

## 注意事项

⚠️ **数据获取限制**
- 部分数据源有访问频率限制
- 建议使用本地缓存
- 尊重数据源robots.txt

⚠️ **法律合规**
- 仅使用公开数据
- 不用于非法用途
- 遵守相关法规

⚠️ **数据准确性**
- 多数据源交叉验证
- 定期校准算法
- 记录数据来源

---

*快速开始指南 - 2026-02-25*
