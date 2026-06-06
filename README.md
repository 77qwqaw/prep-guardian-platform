# 知药护身 ｜ HIV 预防辅助平台

一个基于 Streamlit 的 HIV 预防科普与辅助评估平台（中文界面）。涵盖药物保护浓度（PrEP/PEP 药代动力学）、单次暴露传播概率、行为风险评估与 SIR 群体传播模拟等模型，帮助用户了解暴露风险与用药保护情况。

> 仅用于科普与教育，不能替代专业医疗诊断与建议。

## 代码分层：哪里用到了「后端」模型

项目分两层：`src/app.py` 是 Streamlit 前端（页面、样式、科普文案），`src/pharmacokinetic_models.py` 是「后端」模型层（纯 numpy 的科学计算，不依赖 streamlit）。

9 个页面中**只有 2 个真正调用了模型层**，其余 7 个（首页、科普、风险、医疗、个人工具、政策、故事）都是纯前端的科普内容：

- **「评估」页**（AI 辅助评估）—— 核心计算页。根据用户输入调用：
  - `pk_3comp` / `pk_long_acting`：口服 / 长效注射剂的药物浓度药代动力学；
  - `protection_prob`：浓度 → 保护概率；
  - `behavior_prob` / `pep_priority_score` / `prep_need_prob`：行为风险与 PEP/PrEP 决策；
  - `score_protection`：综合保护评分；
  - 并通过反复调用上述 PK + `protection_prob` 绘制群体分布与时间序列曲线。
- **「数据洞察」页** —— 流行病学可视化。调用：
  - `hiv_transmission_prob`：单次暴露 HIV 传播概率；
  - `sir_simulation`：SIR 群体传播模拟。

> 模型层中 `tfv_dp_model`、`combined_risk_score`、`score`、`numerical_stability_test`、`batch_risk_analysis` 等函数目前未被前端调用，仅由测试覆盖，属预留/可供扩展的计算能力。

## 运行方式

需要 Python 3.10+。

```bash
# 1. 安装依赖
pip install streamlit numpy plotly scipy

# 2. 启动应用
streamlit run src/app.py
```

启动后浏览器会自动打开（默认 http://localhost:8501）。

## 运行测试

科学模型函数都在 `src/pharmacokinetic_models.py`（不依赖 streamlit），测试位于 `tests/` 下，可直接运行：

```bash
pip install pytest numpy scipy
python -m pytest -q
```

测试分为单元（`tests/unit/`）、集成（`tests/integration/`）、冒烟（`tests/smoke/`）三类，详见 [`tests/README.md`](tests/README.md)。
