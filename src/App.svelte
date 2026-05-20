<script>
  const languages = {
    en: {
      name: "English",
      title: "FIRE Atlas",
      subtitle: "A practical FIRE planner for the U.S., China, and a possible Spain move.",
      region: "Scenario",
      language: "Language",
      start: "Starting Point",
      assumptions: "Core Assumptions",
      advanced: "Model Details",
      results: "Plan",
      currentAge: "Current age",
      retireAge: "Target retirement age",
      annualSpend: "Annual living cost",
      currentAssets: "Invested assets today",
      annualSavings: "Annual new investments",
      recurringIncome: "Annual recurring income in retirement",
      healthcare: "Annual healthcare reserve",
      relocation: "One-time relocation reserve",
      returnRate: "Pre-retirement annual return",
      withdrawalRate: "Safe withdrawal rate",
      taxDrag: "Retirement tax drag",
      countryBuffer: "Country / FX buffer",
      accessiblePercent: "Assets accessible before 59.5",
      fireNumber: "Target FIRE number",
      investedNeed: "Invested portfolio needed",
      projected: "Projected at retirement",
      gap: "Gap",
      monthlySpend: "Monthly spend",
      progress: "Projected progress",
      years: "years",
      copy: "Copy result",
      print: "Print / Save PDF",
      reset: "Reset",
      copied: "Copied.",
      enough: "On these assumptions, the plan reaches the target portfolio by retirement age.",
      close: "Close. Small changes to age, spend, or savings can bridge the gap.",
      short: "Not enough yet. The largest levers are retirement age, annual spend, and annual investments.",
      tableRate: "SWR",
      tableMultiple: "Spend multiple",
      tableNeed: "Portfolio",
      noteLabel: "Country note",
      assumptionsNote: "This is planning math, not tax or immigration advice. Use it to compare scenarios before building a detailed plan.",
      netSpend: "Net portfolio-funded spend",
      effectiveSpend: "Grossed-up spend after tax and buffer",
      bridgeTarget: "Bridge target",
      accessible: "Accessible at retirement",
      presetLean: "Lean",
      presetBase: "Base",
      presetComfort: "Comfort",
    },
    zh: {
      name: "中文",
      title: "FIRE Atlas",
      subtitle: "一个能同时比较美国、中国、以及可能去西班牙 FIRE 的实用模型。",
      region: "场景",
      language: "语言",
      start: "先选起点",
      assumptions: "核心假设",
      advanced: "模型细节",
      results: "规划结果",
      currentAge: "现在年龄",
      retireAge: "目标退休年龄",
      annualSpend: "年度生活成本",
      currentAssets: "现在可投资资产",
      annualSavings: "每年新增投资",
      recurringIncome: "退休后年度稳定收入",
      healthcare: "年度医疗预留",
      relocation: "一次性搬迁预留",
      returnRate: "退休前年化收益",
      withdrawalRate: "安全提款率",
      taxDrag: "退休现金流税负",
      countryBuffer: "国家 / 汇率缓冲",
      accessiblePercent: "59.5 岁前可动用资产",
      fireNumber: "目标 FIRE Number",
      investedNeed: "需要的投资组合",
      projected: "退休时预计资产",
      gap: "预计差额",
      monthlySpend: "每月可花",
      progress: "目标进度",
      years: "年",
      copy: "复制结果",
      print: "打印 / 保存 PDF",
      reset: "恢复默认",
      copied: "已复制。",
      enough: "按当前假设，到目标年龄可以覆盖 FIRE 目标。",
      close: "很接近。退休年龄、年度开销、每年投入稍微调整就可能补上。",
      short: "暂时不够。最有用的杠杆通常是退休年龄、年度开销、每年投入。",
      tableRate: "提款率",
      tableMultiple: "开销倍数",
      tableNeed: "需要资产",
      noteLabel: "国家提示",
      assumptionsNote: "这是规划模型，不是税务或移民建议。适合先比较场景，再做精算。",
      netSpend: "需要投资组合承担的开销",
      effectiveSpend: "税和缓冲后的总开销",
      bridgeTarget: "提前退休 bridge 目标",
      accessible: "退休时可提前动用资产",
      presetLean: "保守",
      presetBase: "标准",
      presetComfort: "宽裕",
    },
  };

  const scenarios = {
    us: {
      label: { en: "United States", zh: "美国" },
      currency: "USD",
      symbol: "$",
      locale: "en-US",
      note: {
        en: "For early U.S. retirement, watch the bridge before age 59.5. Taxable assets, cash, Roth basis, and planned Roth conversions matter more than the headline FIRE number.",
        zh: "美国提前退休重点看 59.5 岁前的 bridge。taxable、现金、Roth basis、Roth conversion 计划，往往比单个 FIRE number 更关键。",
      },
      ranges: {
        annualSpend: [30000, 300000, 5000],
        currentAssets: [0, 5000000, 25000],
        annualSavings: [0, 250000, 5000],
        recurringIncome: [0, 120000, 1000],
        healthcare: [0, 50000, 1000],
        relocation: [0, 250000, 5000],
      },
      presets: [
        { key: "presetLean", currentAge: 40, retireAge: 60, annualSpend: 65000, currentAssets: 500000, annualSavings: 35000, recurringIncome: 0, healthcare: 12000, relocation: 0, returnRate: 4.5, withdrawalRate: 3.5, taxDrag: 12, countryBuffer: 5, accessiblePercent: 50 },
        { key: "presetBase", currentAge: 35, retireAge: 55, annualSpend: 110000, currentAssets: 900000, annualSavings: 65000, recurringIncome: 0, healthcare: 18000, relocation: 0, returnRate: 5.5, withdrawalRate: 3.75, taxDrag: 15, countryBuffer: 7, accessiblePercent: 60 },
        { key: "presetComfort", currentAge: 35, retireAge: 50, annualSpend: 170000, currentAssets: 1500000, annualSavings: 100000, recurringIncome: 0, healthcare: 24000, relocation: 0, returnRate: 6, withdrawalRate: 3.5, taxDrag: 18, countryBuffer: 8, accessiblePercent: 65 },
      ],
    },
    cn: {
      label: { en: "China", zh: "中国" },
      currency: "CNY",
      symbol: "¥",
      locale: "zh-CN",
      note: {
        en: "For China, this treats deposits, funds, stocks, and pension balances as one investable pool. Social security, rental income, and family support are better modeled as recurring income.",
        zh: "中国场景把存款、基金、股票、养老金先合并成一个可投资资产池。社保、房租收入、家庭支持更适合作为稳定收入单独填。",
      },
      ranges: {
        annualSpend: [60000, 1000000, 10000],
        currentAssets: [0, 20000000, 100000],
        annualSavings: [0, 1000000, 10000],
        recurringIncome: [0, 400000, 5000],
        healthcare: [0, 150000, 2500],
        relocation: [0, 1000000, 10000],
      },
      presets: [
        { key: "presetLean", currentAge: 45, retireAge: 60, annualSpend: 120000, currentAssets: 1500000, annualSavings: 120000, recurringIncome: 36000, healthcare: 20000, relocation: 0, returnRate: 3.5, withdrawalRate: 3.25, taxDrag: 5, countryBuffer: 8, accessiblePercent: 100 },
        { key: "presetBase", currentAge: 40, retireAge: 55, annualSpend: 240000, currentAssets: 3000000, annualSavings: 240000, recurringIncome: 60000, healthcare: 40000, relocation: 0, returnRate: 4.5, withdrawalRate: 3.5, taxDrag: 8, countryBuffer: 10, accessiblePercent: 100 },
        { key: "presetComfort", currentAge: 38, retireAge: 50, annualSpend: 420000, currentAssets: 6000000, annualSavings: 400000, recurringIncome: 100000, healthcare: 70000, relocation: 0, returnRate: 5, withdrawalRate: 3.25, taxDrag: 10, countryBuffer: 12, accessiblePercent: 100 },
      ],
    },
    es: {
      label: { en: "Spain", zh: "西班牙" },
      currency: "EUR",
      symbol: "€",
      locale: "es-ES",
      note: {
        en: "Spain needs more than a cost-of-living swap. Model private healthcare, residency buffer, FX/country risk, and tax drag on withdrawals. Rental income, pensions, and dividends can reduce the portfolio-funded spend.",
        zh: "西班牙不只是换一个生活成本数字。需要把私立医保、居留缓冲、汇率/国家风险、提款税负放进模型。房租、养老金、股息等稳定收入可以抵扣投资组合需要承担的开销。",
      },
      ranges: {
        annualSpend: [24000, 180000, 2000],
        currentAssets: [0, 5000000, 25000],
        annualSavings: [0, 250000, 5000],
        recurringIncome: [0, 120000, 1000],
        healthcare: [0, 30000, 500],
        relocation: [0, 250000, 5000],
      },
      presets: [
        { key: "presetLean", currentAge: 40, retireAge: 55, annualSpend: 42000, currentAssets: 650000, annualSavings: 45000, recurringIncome: 0, healthcare: 6000, relocation: 60000, returnRate: 4.5, withdrawalRate: 3.25, taxDrag: 18, countryBuffer: 12, accessiblePercent: 85 },
        { key: "presetBase", currentAge: 38, retireAge: 52, annualSpend: 70000, currentAssets: 1100000, annualSavings: 75000, recurringIncome: 12000, healthcare: 9000, relocation: 90000, returnRate: 5, withdrawalRate: 3.25, taxDrag: 22, countryBuffer: 15, accessiblePercent: 85 },
        { key: "presetComfort", currentAge: 35, retireAge: 50, annualSpend: 110000, currentAssets: 1800000, annualSavings: 120000, recurringIncome: 18000, healthcare: 12000, relocation: 140000, returnRate: 5.5, withdrawalRate: 3, taxDrag: 25, countryBuffer: 18, accessiblePercent: 90 },
      ],
    },
  };

  const fields = ["currentAge", "retireAge", "annualSpend", "currentAssets", "annualSavings", "recurringIncome", "healthcare", "relocation", "returnRate", "withdrawalRate", "taxDrag", "countryBuffer", "accessiblePercent"];

  let lang = $state("en");
  let scenarioKey = $state("es");
  let activePreset = $state(1);
  let copied = $state(false);
  let values = $state({});

  let t = $derived(languages[lang]);
  let scenario = $derived(scenarios[scenarioKey]);
  let years = $derived(Math.max(0, values.retireAge - values.currentAge));
  let netSpend = $derived(Math.max(0, values.annualSpend + values.healthcare - values.recurringIncome));
  let effectiveSpend = $derived(netSpend * (1 + values.taxDrag / 100) * (1 + values.countryBuffer / 100));
  let investedNeed = $derived(effectiveSpend / Math.max(0.0001, values.withdrawalRate / 100));
  let fireNumber = $derived(investedNeed + values.relocation);
  let projectedAssets = $derived(futureValue(values.currentAssets, values.annualSavings, years, values.returnRate / 100));
  let gap = $derived(projectedAssets - fireNumber);
  let progress = $derived(fireNumber > 0 ? Math.max(0, Math.min(100, projectedAssets / fireNumber * 100)) : 0);
  let bridgeYears = $derived(scenarioKey === "us" ? Math.max(0, Math.min(10, 59.5 - values.retireAge)) : 0);
  let bridgeTarget = $derived(bridgeYears * effectiveSpend);
  let accessibleAtRetire = $derived(projectedAssets * (values.accessiblePercent / 100));
  let summary = $derived([
    t.title,
    `${t.region}: ${scenario.label[lang]} (${scenario.currency})`,
    `${t.currentAge}: ${values.currentAge}`,
    `${t.retireAge}: ${values.retireAge}`,
    `${t.annualSpend}: ${money(values.annualSpend)}`,
    `${t.healthcare}: ${money(values.healthcare)}`,
    `${t.recurringIncome}: ${money(values.recurringIncome)}`,
    `${t.effectiveSpend}: ${money(effectiveSpend)}`,
    `${t.withdrawalRate}: ${values.withdrawalRate.toFixed(2)}%`,
    `${t.fireNumber}: ${money(fireNumber)}`,
    `${t.projected}: ${money(projectedAssets)}`,
    gap >= 0 ? `${t.gap}: +${money(gap)}` : `${t.gap}: -${money(Math.abs(gap))}`,
  ].join("\n"));

  function futureValue(balance, contributionPerYear, durationYears, rate) {
    const y = Math.max(0, durationYears);
    const r = Math.max(0, rate);
    if (y <= 0) return Math.max(0, balance);
    if (r === 0) return Math.max(0, balance) + Math.max(0, contributionPerYear) * y;
    return Math.max(0, balance) * Math.pow(1 + r, y) + Math.max(0, contributionPerYear) * ((Math.pow(1 + r, y) - 1) / r);
  }

  function compactMoney(value) {
    const sign = value < 0 ? "-" : "";
    const abs = Math.abs(value);
    if (scenario.currency === "CNY") {
      if (abs >= 100000000) return `${sign}${scenario.symbol}${(abs / 100000000).toFixed(abs >= 1000000000 ? 1 : 2)}亿`;
      if (abs >= 10000) return `${sign}${scenario.symbol}${(abs / 10000).toFixed(abs >= 1000000 ? 0 : 1)}万`;
    }
    if (abs >= 1000000) return `${sign}${scenario.symbol}${(abs / 1000000).toFixed(abs >= 10000000 ? 1 : 2)}M`;
    return `${sign}${scenario.symbol}${Math.round(abs).toLocaleString(scenario.locale)}`;
  }

  function money(value) {
    return `${scenario.symbol}${Math.round(value).toLocaleString(scenario.locale)}`;
  }

  function applyPreset(index = activePreset) {
    activePreset = index;
    values = { ...scenario.presets[index] };
    copied = false;
  }

  function switchScenario(key) {
    scenarioKey = key;
    activePreset = 1;
    applyPreset(1);
  }

  function setNumber(key, value) {
    values = { ...values, [key]: Number(value) };
    copied = false;
  }

  async function copyResult() {
    await navigator.clipboard.writeText(summary);
    copied = true;
  }

  function pct(value, digits = 0) {
    return `${value.toFixed(digits)}%`;
  }

  function tickValue(value, kind) {
    if (kind === "age") return `${value}`;
    if (kind === "percent") return pct(value, value % 1 ? 1 : 0);
    return compactMoney(value);
  }

  function statusClass() {
    if (gap >= 0) return "good";
    if (projectedAssets / fireNumber >= 0.85) return "warn";
    return "bad";
  }

  function statusText() {
    if (gap >= 0) return t.enough;
    if (projectedAssets / fireNumber >= 0.85) return t.close;
    return t.short;
  }

  $effect(() => {
    document.documentElement.lang = lang === "zh" ? "zh-CN" : "en";
  });

  applyPreset(1);
</script>

<svelte:head>
  <title>{t.title}</title>
</svelte:head>

<main class="wrap">
  <header class="hero">
    <div>
      <p class="kicker">{scenario.label[lang]} / {scenario.currency}</p>
      <h1>{t.title}</h1>
      <p class="sub">{t.subtitle}</p>
    </div>
    <div class="switches">
      <div class="segmented" aria-label={t.language}>
        {#each Object.entries(languages) as [key, item]}
          <button type="button" class:active={lang === key} onclick={() => (lang = key)}>{item.name}</button>
        {/each}
      </div>
      <div class="segmented scenario" aria-label={t.region}>
        {#each Object.entries(scenarios) as [key, item]}
          <button type="button" class:active={scenarioKey === key} onclick={() => switchScenario(key)}>{item.label[lang]}</button>
        {/each}
      </div>
    </div>
  </header>

  <div class="layout">
    <section class="panel inputs">
      <div class="panel-title">
        <h2>{t.start}</h2>
        <div class="presets">
          {#each scenario.presets as preset, index}
            <button type="button" class:active={activePreset === index} onclick={() => applyPreset(index)}>{t[preset.key]}</button>
          {/each}
        </div>
      </div>

      <div class="field-grid">
        {@render Field(t.currentAge, `${values.currentAge} ${t.years}`, "currentAge", 25, 75, 1, values.currentAge, setNumber, "age")}
        {@render Field(t.retireAge, `${values.retireAge} ${t.years}`, "retireAge", 40, 85, 1, values.retireAge, setNumber, "age")}
      </div>

      <h3>{t.assumptions}</h3>
      {@render Field(t.annualSpend, `${compactMoney(values.annualSpend)} / yr`, "annualSpend", scenario.ranges.annualSpend[0], scenario.ranges.annualSpend[1], scenario.ranges.annualSpend[2], values.annualSpend, setNumber, "money")}
      {@render Field(t.currentAssets, compactMoney(values.currentAssets), "currentAssets", scenario.ranges.currentAssets[0], scenario.ranges.currentAssets[1], scenario.ranges.currentAssets[2], values.currentAssets, setNumber, "money")}
      {@render Field(t.annualSavings, `${compactMoney(values.annualSavings)} / yr`, "annualSavings", scenario.ranges.annualSavings[0], scenario.ranges.annualSavings[1], scenario.ranges.annualSavings[2], values.annualSavings, setNumber, "money")}
      {@render Field(t.recurringIncome, `${compactMoney(values.recurringIncome)} / yr`, "recurringIncome", scenario.ranges.recurringIncome[0], scenario.ranges.recurringIncome[1], scenario.ranges.recurringIncome[2], values.recurringIncome, setNumber, "money")}

      <details open>
        <summary>{t.advanced}</summary>
        {@render Field(t.healthcare, `${compactMoney(values.healthcare)} / yr`, "healthcare", scenario.ranges.healthcare[0], scenario.ranges.healthcare[1], scenario.ranges.healthcare[2], values.healthcare, setNumber, "money")}
        {@render Field(t.relocation, compactMoney(values.relocation), "relocation", scenario.ranges.relocation[0], scenario.ranges.relocation[1], scenario.ranges.relocation[2], values.relocation, setNumber, "money")}
        {@render Field(t.returnRate, pct(values.returnRate, 1), "returnRate", 0, 10, 0.5, values.returnRate, setNumber, "percent")}
        {@render Field(t.withdrawalRate, pct(values.withdrawalRate, 2), "withdrawalRate", 2.5, 5, 0.25, values.withdrawalRate, setNumber, "percent")}
        {@render Field(t.taxDrag, pct(values.taxDrag), "taxDrag", 0, 35, 1, values.taxDrag, setNumber, "percent")}
        {@render Field(t.countryBuffer, pct(values.countryBuffer), "countryBuffer", 0, 30, 1, values.countryBuffer, setNumber, "percent")}
        {@render Field(t.accessiblePercent, pct(values.accessiblePercent), "accessiblePercent", 0, 100, 5, values.accessiblePercent, setNumber, "percent")}
      </details>
    </section>

    <section class="panel output">
      <h2>{t.results}</h2>
      <div class="result-hero">
        <div>
          <span>{t.fireNumber}</span>
          <strong>{compactMoney(fireNumber)}</strong>
        </div>
        <p>{t.effectiveSpend}: {compactMoney(effectiveSpend)} / yr</p>
      </div>

      <div class="metrics">
        {@render Metric(t.investedNeed, compactMoney(investedNeed), `${(100 / values.withdrawalRate).toFixed(1)}x`)}
        {@render Metric(t.projected, compactMoney(projectedAssets), `${years} ${t.years}`)}
        {@render Metric(t.gap, compactMoney(gap), gap >= 0 ? "+" : "-")}
        {@render Metric(t.monthlySpend, compactMoney(values.annualSpend / 12), t.annualSpend)}
      </div>

      <div class="progress-shell" aria-label={t.progress}>
        <div class="progress-bar" style={`width:${progress}%`}></div>
      </div>
      <p class="progress-text">{t.progress}: {progress.toFixed(0)}%</p>

      <div class={`status ${statusClass()}`}>{statusText()}</div>

      <div class="note-box">
        <b>{t.noteLabel}</b>
        <p>{scenario.note[lang]}</p>
        {#if scenarioKey === "us"}
          <p>{t.bridgeTarget}: {compactMoney(bridgeTarget)}. {t.accessible}: {compactMoney(accessibleAtRetire)}.</p>
        {/if}
      </div>

      <div class="formula">
        <div><span>{t.netSpend}</span><b>{compactMoney(netSpend)}</b></div>
        <div><span>{t.taxDrag}</span><b>{pct(values.taxDrag)}</b></div>
        <div><span>{t.countryBuffer}</span><b>{pct(values.countryBuffer)}</b></div>
        <div><span>{t.relocation}</span><b>{compactMoney(values.relocation)}</b></div>
      </div>

      <table>
        <thead>
          <tr><th>{t.tableRate}</th><th>{t.tableMultiple}</th><th>{t.tableNeed}</th></tr>
        </thead>
        <tbody>
          {#each [4, 3.75, 3.5, 3.25, 3] as rate}
            <tr class:selected={Math.abs(rate - values.withdrawalRate) < 0.001}>
              <td>{rate.toFixed(rate % 1 ? 2 : 0)}%</td>
              <td>{(100 / rate).toFixed(1)}x</td>
              <td>{compactMoney(effectiveSpend / (rate / 100) + values.relocation)}</td>
            </tr>
          {/each}
        </tbody>
      </table>

      <p class="small">{t.assumptionsNote}</p>
      <div class="actions">
        <button type="button" class="primary" onclick={copyResult}>{copied ? t.copied : t.copy}</button>
        <button type="button" onclick={() => window.print()}>{t.print}</button>
        <button type="button" onclick={() => applyPreset(activePreset)}>{t.reset}</button>
      </div>
    </section>
  </div>
</main>

{#snippet rangeTicks(min, max, kind)}
  <div class="ticks"><span>{tickValue(min, kind)}</span><span>{tickValue((min + max) / 2, kind)}</span><span>{tickValue(max, kind)}</span></div>
{/snippet}

{#snippet Field(label, value, id, min, max, step, bindValue, onInput, tickKind)}
  <div class="field">
    <div class="field-head">
      <label for={id}>{label}</label>
      <span>{value}</span>
    </div>
    <input id={id} type="range" {min} {max} {step} value={bindValue} oninput={(event) => onInput(id, event.currentTarget.value)} />
    {@render rangeTicks(min, max, tickKind)}
  </div>
{/snippet}

{#snippet Metric(label, value, note)}
  <div class="metric">
    <span>{label}</span>
    <strong>{value}</strong>
    <small>{note}</small>
  </div>
{/snippet}
