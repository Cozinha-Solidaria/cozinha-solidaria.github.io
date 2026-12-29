# CONTEXTO — Cozinha Solidária AMORCRUSP

> **Status Atual:** Produção / Deploy direto no GitHub Pages (arquivo único autocontido `index.html`)  
> **Última Atualização:** Dezembro de 2026  
> **Arquitetura:** Single-File SPA (HTML5 + Tailwind CSS CDN + Vanilla JS + Chart.js v4 + Lucide Icons + Supabase JS v2)

---

## 1. Visão Geral do Projeto

O painel **Cozinha Solidária | AMORCRUSP** é um sistema comunitário de transparência pública, gestão operacional, contabilidade gerencial, inteligência preditiva e prestação de contas das edições da Cozinha Solidária no CRUSP (USP — Campus Butantã).

### Princípios Arquiteturais
* **Single-File Mandate:** Toda a aplicação (HTML, CSS, JS, dados iniciais de fallback e 3 logos institucionais em Base64) reside em um único `index.html`, pronto para deploy estático no GitHub Pages sem etapa de build.
* **Modo Híbrido (Nuvem Supabase + Demo Local):** Conecta-se automaticamente ao Supabase via `config.js` externo ou fallback de produção embutido (`PROD_SUPABASE_URL` / `PROD_SUPABASE_ANON_KEY`). Em caso de indisponibilidade, opera em **Demo Local** com persistência em `localStorage`.
* **RBAC (Controle de Acesso):**
  * **Transparência Pública (Somente Leitura):** Qualquer morador visualiza todos os indicadores, gráficos, auditoria, dicionário e gera relatórios PDF/Backup.
  * **Área da Gestão (Autenticada via Supabase Auth):** Habilita criação, edição, exclusão, anexação de cupons fiscais, ajuste de parâmetros contábeis/preditivos e salvamento em nuvem.
* **Tolerância a Migrações Incrementais (`dbFlags`):** O front-end detecta automaticamente a presença de colunas e tabelas opcionais (`tempo_operacao_min`, `quebra_estrutural`, `dados_operacao`, `equipamentos_capex`, `audit_log`, `receitas_padrao`), degradando de forma segura sem quebrar a interface.

---

## 2. Identidade Visual, UX e Recursos Transversais

* **Identidade Institucional (`BRAND_LOGOS`):** 3 logos embutidas em Base64 (*Gestão Bumba Meu Boi*, *AMORCRUSP* e *Patente & Autoria*) exibidas na faixa superior (`#institutional-top-bar`) e na chancela oficial da última página do Relatório PDF.
* **Abertura Vetorial (`#bull-intro-splash`):** Animação SVG/CSS do boi geométrico com auto-entrada rápida e botão de replay ao clicar na logo pessoal.
* **Tema Dia / Noite (`#theme-toggle-btn`):**
  * **Modo Dia:** Paleta clara clássica (`#FAF8F5` creme, `#C85A32` terracota, `#2F6F4E` verde oliva).
  * **Modo Noite:** Paleta escura obsidiana (`#0B0A08`) com acentos em amarelo ouro (`#FBD908`) e esmeralda (`#34D399`), sincronizada com `Chart.js` (`getChartTheme()`). As páginas A4 do PDF permanecem sempre em modo papel claro.
* **Dicionário Interativo (`GLOSSARY_TERMS`):** 43 termos contábeis, estatísticos e operacionais acessíveis pelo botão **Dicionário** no cabeçalho ou pelos botões `i` (`.info-i-btn`) distribuídos nas abas.
* **Backup Aberto:** Exportação integral em `.JSON` e planilhas `.CSV` (UTF-8 com BOM) para Edições, Estoque, CAPEX, Auditoria e Variações (Aba 9).

---

## 3. Estrutura das 9 Abas do Sistema

1. **Aba 1 — Controle Global (`#tab-global`):** KPIs gerais, formulário de lançamento/edição (com cálculo em tempo real de Demanda Total e Custo/Pessoa), upload/visualização de cupom fiscal, importação via CSV, gráfico combinado (Demanda × Custo/Pessoa) e histórico com atalho direto para PDF individual (`openReportModal(ed.id)`).
2. **Aba 2 — Custos & SROI (`#tab-custos`):** Regressão de estrutura de custos (`CT = CF + CVu · Q`), curva de diluição unitária, simulador interativo de escala, valoração de Mão de Obra Direta Voluntária (MOD) e cálculo de Retorno Social do Investimento (`SROI`) e Alavancagem Solidária.
3. **Aba 3 — Modelos Preditivos (`#tab-preditivo`):** Torneio automático (*Auto-Forecast*) entre **MQO** (Regressão Múltipla com variáveis editáveis 0/1), **SES** (Suavização Exponencial Simples) e **Holt** (Suavização Dupla com Tendência), com controle de *burn-in*, janela temporal, marcação de quebras estruturais (`⚡`), banda IC 95% e painel expansível de diagnósticos econométricos (Student-t, Distribuição F, p-valores, R² Ajustado, AIC/BIC).
4. **Aba 4 — Ficha de Estoque (`#tab-estoque`):** Inventário completo (Dispensa e Geladeira) com filtros por local/categoria/status/validade, ordenação, alertas automáticos de vencimento e ajuste rápido `− / +` de unidades.
5. **Aba 5 — Equipamentos & CAPEX (`#tab-capex`):** Mapeamento de gargalos estruturais, gráfico de bolhas (Frequência × Impacto × Custo), ranking Top 3 por `Score = Frequência × Impacto` e botão `+1 Gargalo`.
6. **Aba 6 — Trilha de Auditoria (`#tab-auditoria`):** Log imutável (somente leitura) de `INSERT`, `UPDATE` e `DELETE` com modal de comparação *Antes × Depois* (`openAuditDiffModal`).
7. **Aba 7 — Receitas & Compras (`#tab-receitas`):** Ficha Técnica (BOM) integrada à previsão campeã da Aba 3, calibrador de **Proporção Áurea** (água:arroz, arroz:feijão, cota vegetariana, margem de segurança), cruzamento automático com a Ficha de Estoque e cópia formatada para WhatsApp.
8. **Aba 8 — Operação & BPMN (`#tab-operacao`):**
   * *Checklist BPMN (5 etapas / 19 tarefas)* + Cronômetro de Cocção vs. padrão de 180 min.
   * *Contador de Expedição Mobile (+1 Padrão / +1 Veg)* com modo tela cheia, marcação de divulgação, cálculo de Horário de Pico (janela deslizante de 10 min) e envio direto para a Aba 1.
9. **Aba 9 — Variações & Desvios (`#tab-variacoes`):** Contabilidade Gerencial no padrão **Horngren / CMA**:
   * **Nível 1 (Estático):** `VOE = Real − OE`.
   * **Nível 2 (Flexível):** Decomposição em Variação de Volume de Atividade (`VV`, classificada como `+Q` Expansão / `−Q` Retração) e Variação do Orçamento Flexível (`VOF`, com convenção `F` Favorável / `D` Desfavorável).
   * **Reconciliação Variável (CVP) × Absorção:** `VOF_Abs = V_gasto(CVP) + V_cap(Fixo)`.
   * **Simulador Ex-Post de Mercado (Planning vs. Operational Variance)**, **Regime de Caixa × Competência (CMV Ajustado)**, **Eficiência de MOD Voluntária Flexível vs. Lead Time (SLA 180m)**, **Matriz de Responsabilidade por Magnitude Bruta (`∑|Vᵢ|`)**, acurácia de demanda (`MAE`, `RMSE`, `MAPE`) e **Nível 3 opcional por Insumo (SKU)** (`VP` e `VQ`).

---

## 4. Relatório Executivo em PDF (Multi-Página Dinâmico)

O gerador de Relatório PDF (`openReportModal`, `buildEditionReportHTML`, `previewEditionPDF`, `generateEditionPDF`) foi expandido para operar como dossiê consolidado ou individual:

### 4.1. Seletor de Período e Edições (sem calendário)
Controlado por `pdfReportState` e `#pdf-scope-mode`, com 5 modos de abrangência que recalculam todos os indicadores, tabelas e gráficos exclusivamente sobre o recorte escolhido:
1. **Todo o Período (Consolidado Geral):** reúne todas as edições da base.
2. **Período Específico (`#pdf-period-select`):** populado dinamicamente a partir das datas cadastradas (Semestres, Trimestres, Meses, Ano Completo e Recortes Rápidos como *Últimas 4/6 edições* e *Apenas edições com caixa fechado*).
3. **Intervalo de Edições (De → Até):** selects `#pdf-range-start` e `#pdf-range-end`.
4. **Edição Específica (Individual):** select `#pdf-ed-select` (mantendo compatibilidade com o botão `📄 PDF` da Aba 1).
5. **Seleção Personalizada:** checkboxes clicáveis por edição com atalhos (*Todas*, *Só fechadas*, *Últimas 4*).

### 4.2. Expansão Dinâmica (> 5 Páginas A4 · Zero Corte de Texto)
* **CSS de Impressão e Prévia:** A Capa (`.pdf-page-cover`) permanece travada em 1 folha A4 (`297mm`), enquanto todas as páginas de conteúdo (`.pdf-page`) usam `height: auto !important`, `max-height: none !important` e `overflow: visible !important`, com repetição automática de `thead` em quebras de página.
* **Paginador Automático (`splitTextIntoPdfChunks`):** 8 campos de narrativa redimensionáveis (*Resumo Executivo*, *Mise en Place*, *Expedição*, *Custos & SROI*, *Modelos Preditivos*, *Variações & Desvios — Aba 9*, *Gargalos/CAPEX/Estoque* e *Conclusão*) com contador de palavras/caracteres e estimativa de páginas ao vivo. Textos longos geram páginas editoriais de continuação numeradas (`Página XX / NN`) e atualizam dinamicamente o **Sumário Estruturado** da Capa.
* **Persistência:** No modo individual (Área da Gestão), salva em `ed.dados_operacao`; nos modos consolidados/por período, salva por recorte em `localStorage` (`cozinha_solidaria_pdf_narratives_v2`), com botão **Regerar p/ este recorte**.

### 4.3. Integração da Aba 9 no PDF
* `computeVarianceModel(editionsSubset = null)` e os modelos preditivos (`getActiveSeries`, `computeMQO`, `computeSES`, `computeHolt`, `getChampionForecast`) aceitam subconjunto opcional de edições.
* O capítulo da **Aba 9** no PDF inclui:
  * **4 KPIs do recorte:** `OE`, `OF`, `Real (Caixa/CMV)` e `VOE` com selos `F/D` e `+Q/−Q`.
  * **Gráfico vetorial SVG (`buildPdfVarianceWaterfallSvg`):** Ponte Orçamentária do recorte (`OE → ± Volume → ± Sim. Mercado → ± VOF Op. → Real`).
  * **Demonstração Gerencial Consolidada (Nível 1 → Nível 2)** + reconciliação **Variável (CVP) × Absorção** e **Eficiência MOD Voluntária**.
  * **Matriz de Responsabilidade por Magnitude Bruta (`∑|Vᵢ|`)** e acurácia de demanda (`MAE`, `RMSE`, `MAPE`).
  * **Tabela Analítica por Edição + Linha Consolidada** e **Quadro Nível 3 por Insumo (SKU)** (exibido automaticamente quando houver SKUs lançados no recorte).

---

## 5. Banco de Dados (Supabase)

Nenhuma alteração adicional no esquema SQL do Supabase foi necessária para a expansão do Relatório PDF e da Aba 9:
* **Tabelas principais:** `edicoes`, `estoque_itens`, `configuracoes`.
* **Tabelas opcionais (Fases 2 e 3):** `equipamentos_capex`, `audit_log`, `receitas_padrao`.
* **Chaves em `configuracoes`:** `mqo_variaveis`, `custo_padrao_default`, `sroi_params`, `proporcao_aurea`, `variacoes_params`.