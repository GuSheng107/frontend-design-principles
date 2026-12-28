# 反例与正例对照

每条规则给一组对照。反例是常见写法，正例是按本原则改写后的结果。

## 1 删掉多余说明

反例：
```html
<h2>订单概览</h2>
<p>本页面展示您的所有订单信息，您可以在这里查看订单状态并进行相关操作。</p>
```

正例：
```html
<h2>订单概览</h2>
<!-- 直接列表，不加说明 -->
```

## 2 删掉标题上的小标签

反例：
```html
<span class="kicker">数据概览</span>
<h2>本月销售额</h2>
```

正例：
```html
<h2>本月销售额</h2>
<!-- 层级由字号决定，不需要眉题 -->
```

## 3 让布局表达关系

反例：三个统计数字并排放在页面顶部，下面一行小字"其中退款率与订单量相关"。

正例：退款率作为订单量的子指标，缩进放在订单量下方，字号小一级。

```html
<div class="metric">
  <strong>1,284</strong>
  <span>订单量</span>
  <div class="sub-metric">退款率 2.1%</div>
</div>
```

## 4 能用图就别用字

反例：
> 华东区销售额最高，占总额的 42%，其次是华北区占 28%，华南区占 18%，其他区域合计占 12%。

正例：一条横向堆叠条，四段长度对应占比，只有最大一段标注文字。

## 5 把选择变成可视化操作

反例：
```html
<select id="range"><option>近7天</option><option>近30天</option><option>本季度</option></select>
<button>确定</button>
```

正例：
```html
<div role="tablist">
  <button role="tab">近 7 天</button>
  <button role="tab" aria-selected="true">近 30 天</button>
  <button role="tab">本季度</button>
</div>
```
点击即切换，图表随之更新。

## 6 每一屏只突出一个重点

反例：顶部三个等宽模块，分别用红、蓝、绿三色背景。

正例：一个主指标占宽 60%，用强调色大字；另两个指标并排放在右侧 40%，用中性灰小字。

## 7 标签只给特别的信息

反例：
```html
<li>订单 A <span class="tag">正常</span></li>
<li>订单 B <span class="tag">正常</span></li>
<li>订单 C <span class="tag">正常</span></li>
```

正例：
```html
<li>订单 A</li>
<li>订单 B</li>
<li>订单 C <span class="tag">已超期</span></li>
```

## 8 别框套框

反例：
```html
<div class="card">
  <div class="card">
    <div class="card">内容</div>
  </div>
</div>
```

正例：
```html
<div class="card">
  <section>内容</section>
  <hr>
  <section>内容</section>
</div>
```
内部分隔用留白或一条分隔线。

## 9 别让卡片一样大

反例：`.card { width: 33.33%; }`，三张卡片内容重要程度不同。

正例：主卡片占两列，次卡片占一列。
```css
.card--primary { grid-column: span 2; }
.card--secondary { grid-column: span 1; }
```

## 10 让设计呼应产品

反例：儿童绘本阅读 App 使用深蓝后台配金色强调，按钮方正。

正例：暖白背景，主色取绘本中常见的橙色，圆形大按钮，插图占首屏主体。

## 11 去掉没用的阴影

反例：
```css
.card { box-shadow: 0 2px 8px rgba(0,0,0,.12); background: #fff; }
```

正例：
```css
.card { background: #fff; }           /* 页面底色为浅灰，靠色差分层 */
.popover { box-shadow: 0 8px 24px rgba(0,0,0,.16); }  /* 只有浮层用阴影 */
```

## 12 文案写出用户的处境

| 场景 | 反例 | 正例 |
|---|---|---|
| 保存 | 保存成功 | 已保存，关闭页面也不会丢 |
| 保存失败 | 系统错误 | 网络断了，内容还在，点这里重试 |
| 空表单 | 请输入内容 | 先写标题，正文可以稍后补 |
| 删除确认 | 确定删除吗 | 删除后 30 天内可从回收站恢复 |
| 加载 | 加载中 | 正在同步昨天的订单，约需 10 秒 |

## 13 去掉渐变和发光

反例：
```css
.btn { background: linear-gradient(135deg, #667eea, #764ba2); box-shadow: 0 0 16px rgba(118,75,162,.6); }
```

正例：
```css
.btn { background: #4f46e5; }
```

## 14 删掉装饰用的 Emoji

反例：
```html
<h2>🚀 快速开始</h2>
<button>✨ 生成</button>
```

正例：
```html
<h2>快速开始</h2>
<button>生成</button>
```

## 15 删掉编造的数字

反例：
```html
<p>已有 <strong>120,000+</strong> 用户选择我们，满意度 <strong>99%</strong></p>
```

正例：有数据则写真实数据并标明来源；没有数据则删掉整段。

## 16 圆角别太圆

反例：
```css
.card { border-radius: 24px; }
.btn  { border-radius: 999px; }
.input{ border-radius: 999px; }
```

正例：
```css
.card { border-radius: 8px; }
.btn  { border-radius: 6px; }
.input{ border-radius: 6px; }
.avatar { border-radius: 999px; }   /* 只有头像、标签用全圆 */
```

## 17 别让间距都一样

反例：
```css
* + * { margin-top: 16px; }
```

正例：
```css
.field + .field      { margin-top: 8px; }   /* 组内 */
.fieldset + .fieldset{ margin-top: 32px; }  /* 组间 */
.section + .section  { margin-top: 64px; }  /* 屏内大段 */
```
