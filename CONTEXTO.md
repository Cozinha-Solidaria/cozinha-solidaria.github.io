# CONTEXTO — Cozinha Solidária AMORCRUSP

> **Status Atual:** Produção / Deploy direto no GitHub Pages (arquivo único autocontido `index.html`)  
> **Última Atualização:** Dezembro de 2026  
> **Arquitetura:** Single-File SPA (HTML5 + Tailwind CSS CDN + Vanilla JS + Chart.js v4 + Lucide Icons + Supabase JS v2 + Web Speech API)

---

## 1. Visão Geral do Projeto

O painel **Cozinha Solidária | AMORCRUSP** é um sistema comunitário de transparência pública, gestão operacional, contabilidade gerencial, inteligência preditiva e prestação de contas das edições da Cozinha Solidária no CRUSP (USP — Campus Butantã).

### Princípios Arquiteturais
* **Single-File Mandate:** Toda a aplicação (HTML, CSS, JS, dados iniciais de fallback e 3 logos institucionais em Base64) reside em um único `index.html`, pronto para deploy estático no GitHub Pages sem etapa de build.
* **Modo Híbrido (Nuvem Supabase + Demo Local):** Conecta-se automaticamente ao Supabase via `config.js` externo ou fallback de produção embutido (`PROD_SUPABASE_URL` / `PROD_SUPABASE_ANON_KEY`). Em caso de indisponibilidade, opera em **Demo Local** com persistência em `localStorage`.
* **RBAC (Controle de Acesso):**
  * **Transparência Pública (Somente Leitura):** Qualquer morador visualiza todos os indicadores, gráficos, premissas de simulação, custos-padrão das receitas, auditoria, dicionário e gera relatórios PDF/Backup.
  * **Área da Gestão (Autenticada via Supabase Auth):** Habilita criação, edição, exclusão, anexação de cupons fiscais, ajuste de parâmetros contábeis/preditivos, edição de custos-padrão das receitas e salvamento em nuvem.
* **Tolerância a Migrações Incrementais (`dbFlags`):** O front-end detecta automaticamente a presença de colunas e tabelas opcionais (`hasTempoColumn`, `hasPhase3EditionCols`, `hasCapexTable`, `hasAuditTable`, `hasRecipesTable`), degradando de forma segura sem quebrar a interface.

---

## 2. Identidade Visual, UX, Assistente de Voz e Recursos Transversais

* **Identidade Institucional (`BRAND_LOGOS`):** 3 logos embutidas em Base64 (*Gestão Bumba Meu Boi*, *AMORCRUSP* e *Patente & Autoria*) exibidas na faixa superior (`#institutional-top-bar`) e na chancela oficial da última página do Relatório PDF.
* **Abertura Vetorial (`#bull-intro-splash`):** Animação SVG/CSS do boi geométrico (`#bull-intro-svg`) com auto-entrada rápida, botão de replay ao clicar na logo pessoal e oculta no `@media print`.
* **Tema Dia / Noite (`#theme-toggle-btn`):**
  * **Modo Dia:** Paleta clara clássica (`#FAF8F5` creme, `#C85A32` terracota, `#2F6F4E` verde oliva).
  * **Modo Noite:** Paleta escura obsidiana (`#0B0A08`) com acentos em amarelo ouro (`#FBD908`) e esmeralda (`#34D399`), persistido em `localStorage` (`cozinha_solidaria_theme`) e sincronizado com todos os **10 gráficos Chart.js** via `getChartTheme()`. As páginas A4 do PDF permanecem sempre em modo papel claro.
* **Dicionário Interativo (`GLOSSARY_TERMS`):** **46 verbetes** contábeis, estatísticos e operacionais acessíveis pelo botão **Dicionário** no cabeçalho ou pelos botões `i` (`.info-i-btn`) distribuídos nas abas (incluindo `custo_padrao_receita`, `monte_carlo`, `web_speech_api` e verbetes CMA da Aba 9).
* **Assistente de Comando de Voz "Mumu" (`#voice-assistant-dock`):** Integrado via Web Speech API (`pt-BR`), com botão touch ampliado, escuta por palavra de ativação (`"Mumu"`), comando para dispensar da tela (`"Mumu, vai embora"`), atalho `Alt+V`, resposta por voz opcional (TTS) e comandos naturais cobrindo todas as 9 abas, o Simulador de Monte Carlo, o cronômetro, a expedição e o tema.
* **Backup Aberto (`openBackupModal`):** Exportação integral em `.JSON` (incluindo `receitas_custos_padrao`) e planilhas `.CSV` (UTF-8 com BOM) para Edições, Estoque, CAPEX, Auditoria e Variações (Aba 9).

---

## 3. Estrutura das 9 Abas do Sistema

1. **Aba 1 — Controle Global (`#tab-global`):** KPIs gerais, formulário de lançamento/edição (com cálculo em tempo real de Demanda Total e Custo/Pessoa), upload/visualização de cupom fiscal, importação via CSV, gráfico combinado (`#chart-global`), histórico e atalho direto para PDF individual (`openReportModal(ed.id)`).
2. **Aba 2 — Custos & SROI (`#tab-custos`):** Regressão de estrutura de custos (`CT = CF + CVu · Q`), filtro `< 20 pessoas`, gráficos (`#chart-cost-total`, `#chart-cost-dilution`, `#chart-sroi`), simulador interativo de escala, valoração de Mão de Obra Direta Voluntária (MOD), cálculo de Retorno Social do Investimento (`SROI`), Multiplicador e tabela editável de duração.
3. **Aba 3 — Modelos Preditivos (`#tab-preditivo`):**
   * **Torneio Auto-Forecast:** Compara **MQO** (Regressão Múltipla com matriz 0/1 editável e simulador), **SES** (Suavização Exponencial Simples) e **Holt** (Suavização Dupla com Tendência), com controle de *burn-in*, janela temporal, dummy de quebra estrutural (`⚡`), banda IC 95% (`#chart-preditivo`) e painel expansível de diagnósticos econométricos (Student-t, Distribuição F, p-valores, R² Ajustado, AIC/BIC).
   * **Simulador de Monte Carlo (`#pred-montecarlo-card` · 5.000 cenários):**
     * Totalmente amarrado à **Receita Base selecionada da Aba 7 (`#mc-inp-recipe`)**, ao **Estoque da Aba 4** e ao **modelo ativo + IC 95% da Aba 3** — sem premissas ocultas nem regras artificiais.
     * Sorteia 5.000 demandas usando a **distribuição t-Student** (com os mesmos graus de liberdade `df` e erro-padrão `se` do modelo ativo, ou Normal opcional) com amostragem por rejeição (`Q̃ ≥ 1`), evitando empilhamento artificial na cauda esquerda do histograma (`#chart-monte-carlo`).
     * Divide cada demanda simulada entre público **Padrão** e **Vegetariano** via amostragem binomial calibrada pela **Cota Veg** da Aba 7.
     * Exibe **Quadro de Premissas Legíveis ao Público (`#mc-public-premises-box`)**, gaveta de ajuste fino ao vivo (`#mc-advanced-panel`, incluindo ligar/desligar abate de estoque da Aba 4 e margem de segurança da Aba 7), 4 cards semafóricos (*Faltar Comida*, *Sobrar da Receita*, *Estourar o Caixa na Lista Líquida* e *Passar de 180 min na Cocção histórica*) e **Tabela de Raio-X por Ingrediente Real (`#mc-ingredients-body`)** com chance de falta, chance de sobra e sobra mediana em unidade física e em `R$`.
4. **Aba 4 — Ficha de Estoque (`#tab-estoque`):** Inventário completo (Dispensa e Geladeira, 78 itens iniciais) com filtros por local/categoria/status/validade, ordenação, alertas automáticos de vencimento e ajuste rápido `− / +` de unidades.
5. **Aba 5 — Equipamentos & CAPEX (`#tab-capex`):** Mapeamento de gargalos estruturais, gráfico de bolhas (`#chart-capex`: Frequência × Impacto × Custo), ranking Top 3 por `Score = Frequência × Impacto`, status e botão `+1 Gargalo`.
6. **Aba 6 — Trilha de Auditoria (`#tab-auditoria`):** Log imutável (somente leitura) de `INSERT`, `UPDATE` e `DELETE` com filtros e modal de comparação *Antes × Depois* (`openAuditDiffModal`).
7. **Aba 7 — Receitas & Compras (`#tab-receitas`):**
   * Ficha Técnica (BOM) integrada à previsão campeã da Aba 3, calibrador de **Proporção Áurea** (água:arroz, arroz:feijão, gramatura de arroz, cota vegetariana, margem de segurança), cruzamento automático com a Ficha de Estoque (ignorando alho triturado) e cópia formatada para WhatsApp.
   * **Custos-Padrão por Insumo Editáveis e Persistentes:** Edição em unidade humana (**R$/kg**, **R$/L**, **R$/un**) tanto no modal de criar/editar receita (`openRecipeModal`, com prévia ao vivo do custo-padrão bruto por prato Padrão e Veg e autopreenchimento a partir do catálogo salvo) quanto diretamente na tabela BOM (`#bom-table-body`, coluna *Custo-Padrão* + botão **Salvar Custos-Padrão** `#btn-save-recipe-costs` + selo de status `#bom-cost-persist-badge`).
   * **Tripla Persistência:** Salvos no JSONB `ingredientes` da tabela `receitas_padrao` (Supabase), espelhados no catálogo `configuracoes.receitas_custos_padrao` (garantindo persistência em nuvem mesmo antes de `migracao-fase3.sql`) e gravados em `localStorage` (`cozinha_solidaria_fase2_data` + `cozinha_solidaria_recipe_costs_v1`) e no Backup `.JSON`.
8. **Aba 8 — Operação & BPMN (`#tab-operacao`):**
   * *Checklist BPMN (5 etapas / 19 tarefas)* + Cronômetro de Cocção vs. padrão de 180 min salvo em `localStorage`.
   * *Contador de Expedição Mobile (+1 Padrão / +1 Veg)* com modo tela cheia, marcação de divulgação, histograma (`#chart-expedicao`), cálculo de Horário de Pico (janela deslizante de 10 min) e sincronização direta com a Aba 1.
9. **Aba 9 — Variações & Desvios (`#tab-variacoes`):** Contabilidade Gerencial no padrão **Horngren / CMA**:
   * **Nível 1 (Estático):** `VOE = Real − OE`.
   * **Nível 2 (Flexível):** Decomposição em Variação de Volume de Atividade (`VV`, classificada como `+Q` Expansão / `−Q` Retração) e Variação do Orçamento Flexível (`VOF`, com convenção `F` Favorável / `D` Desfavorável), com gráficos `#chart-var-waterfall` e `#chart-var-editions`.
   * **Reconciliação Variável (CVP) × Absorção:** `VOF_Abs = V_gasto(CVP) + V_cap(Fixo)`.
   * **Simulador Ex-Post de Mercado (Planning vs. Operational Variance)**, **Regime de Caixa × Competência (CMV Ajustado)**, **Eficiência de MOD Voluntária Flexível vs. Lead Time (SLA 180m)**, **Matriz de Responsabilidade por Magnitude Bruta (`∑|Vᵢ|`)**, acurácia de demanda (`MAE`, `RMSE`, `MAPE`) e **Nível 3 opcional por Insumo (SKU)** (`VP` e `VQ`).

---

## 4. Relatório Executivo em PDF (Multi-Página Dinâmico)

O gerador de Relatório PDF (`openReportModal`, `buildEditionReportHTML`, `previewEditionPDF`, `generateEditionPDF`) opera como dossiê consolidado ou individual:

### 4.1. Seletor de Período e Edições (sem calendário)
Controlado por `pdfReportState` e `#pdf-scope-mode`, com 5 modos de abrangência que recalculam todos os indicadores, tabelas e gráficos exclusivamente sobre o recorte escolhido:
1. **Todo o Período (Consolidado Geral):** reúne todas as edições da base.
2. **Período Específico (`#pdf-period-select`):** populado dinamicamente a partir das datas cadastradas (Semestres, Trimestres, Meses, Ano Completo e Recortes Rápidos).
3. **Intervalo de Edições (De → Até):** selects `#pdf-range-start` e `#pdf-range-end`.
4. **Edição Específica (Individual):** select `#pdf-ed-select` (compatível com o botão `📄 PDF` da Aba 1).
5. **Seleção Personalizada:** checkboxes clicáveis por edição com atalhos (*Todas*, *Só fechadas*, *Últimas 4*).

### 4.2. Expansão Dinâmica (> 5 Páginas A4 · Zero Corte de Texto)
* A Capa (`.pdf-page-cover`) permanece travada em 1 folha A4 (`297mm`), enquanto todas as páginas de conteúdo (`.pdf-page`) expandem dinamicamente (`height: auto`, `overflow: visible`) com repetição de `thead` e paginador automático (`splitTextIntoPdfChunks`) para 8 campos de narrativa editáveis, atualizando o Sumário da Capa.
* **Persistência:** No modo individual (Área da Gestão), salva em `ed.dados_operacao`; nos modos consolidados/por período, salva por recorte em `localStorage` (`cozinha_solidaria_pdf_narratives_v2`).
* **Integração da Aba 9 no PDF:** Inclui KPIs do recorte, ponte orçamentária vetorial SVG (`buildPdfVarianceWaterfallSvg`), demonstração Nível 1 → Nível 2, reconciliação CVP × Absorção, eficiência MOD, matriz de responsabilidade, acurácia de demanda, tabela analítica e quadro Nível 3 SKU quando preenchido.

---

## 5. Banco de Dados (Supabase) e Chaves Locais

Nenhuma alteração adicional no esquema SQL do Supabase foi necessária para a integração do Monte Carlo, custos-padrão das receitas, Aba 9 ou Relatório PDF dinâmico:
* **Tabelas principais:** `edicoes`, `estoque_itens`, `configuracoes`.
* **Tabelas opcionais (Fases 2 e 3):** `equipamentos_capex`, `audit_log`, `receitas_padrao`.
* **Chaves em `configuracoes`:** `mqo_variaveis`, `custo_padrao_default`, `sroi_params`, `proporcao_aurea`, `variacoes_params`, `receitas_custos_padrao`.
* **Chaves em `localStorage`:** `cozinha_solidaria_theme`, `cozinha_solidaria_cloud_creds`, `cozinha_solidaria_fase2_data`, `cozinha_solidaria_recipe_costs_v1`, `cozinha_solidaria_op_session_v1`, `cozinha_solidaria_pdf_narratives_v2`, `cozinha_solidaria_mumu_tts`, `cozinha_solidaria_mumu_wake`.

---

## 6. Prompt-Mestre para Futuras Atualizações do Sistema

> Copie e cole o bloco abaixo (anexando o `index.html` e este `CONTEXTO.md`) sempre que for solicitar novas evoluções ou correções no sistema:

```markdown
Estou anexando o `index.html` atual e o `CONTEXTO.md` do sistema Cozinha Solidária | AMORCRUSP.

PEDIDO DE ATUALIZAÇÃO:
[Descreva aqui, de forma clara e objetiva, a nova funcionalidade, ajuste estatístico/contábil ou melhoria visual desejada.]

REGRAS OBRIGATÓRIAS E INEGOCIÁVEIS (NÃO QUEBRAR NADA DO QUE JÁ EXISTE):
1. ARQUIVO ÚNICO: Entregue o código completo em um único arquivo `index.html` autocontido (HTML + CSS/Tailwind + JS), pronto para deploy direto no GitHub Pages sem etapa de build, sem remover, resumir ou usar comentários do tipo "// resto do código aqui".
2. PRESERVAÇÃO TOTAL DAS 9 ABAS: NÃO altere, NÃO remova e NÃO quebre nenhuma das 9 abas existentes nem seus funcionamentos internos:
   - Aba 1: Controle Global (KPIs, formulário, prévia ao vivo, CSV, gráfico combinado, tabela, cupons e atalho PDF)
   - Aba 2: Custos & SROI (regressão CT = CF + CVu·Q, filtro < 20 pessoas, gráficos, simulador de escala, parâmetros MOD/Refeição, SROI, Multiplicador e tabela editável de duração)
   - Aba 3: Modelos Preditivos (Auto-Forecast Campeão MQO/SES/Holt, burn-in, janela temporal, dummy de quebra estrutural, diagnósticos econométricos com p-valores exatos t/F, AIC/BIC, simulador MQO, matriz 0/1 e Simulador de Monte Carlo 5.000 cenários integrado à receita da Aba 7, estoque da Aba 4, modelo ativo + IC 95% t-Student, premissas legíveis ao público e Raio-X por ingrediente)
   - Aba 4: Ficha de Estoque (Dispensa/Geladeira, 78 itens iniciais, filtros, ordenação, alertas de validade e ajuste rápido +/-)
   - Aba 5: Equipamentos & CAPEX (Score = Frequência × Impacto, botão +1 Gargalo, gráfico de bolhas, Top 3 e status)
   - Aba 6: Auditoria (trilha somente leitura, filtros e modal de diff Antes × Depois)
   - Aba 7: Receitas & Compras (BOM integrado à previsão campeã, Proporção Áurea, cruzamento com estoque ignorando alho triturado, edição/persistência de custos-padrão por insumo em R$/kg, R$/L e R$/un no modal e na tabela, e cópia p/ WhatsApp)
   - Aba 8: Operação & BPMN (Checklist 5 etapas/19 tarefas, cronômetro 180 min em localStorage, Contador de Expedição +1 Prato/+1 Veg, tela cheia, Horário de Pico 10 min e sincronização com Controle Global)
   - Aba 9: Variações & Desvios Horngren/CMA (Nível 1 OE/VOE, Nível 2 OF/VV/VOF com F/D e +Q/−Q, reconciliação Variável CVP × Absorção, Simulador Ex-Post de Mercado, Caixa × Competência CMV, Eficiência MOD, Matriz de Responsabilidade por magnitude bruta, acurácia MAE/RMSE/MAPE, Nível 3 SKU e exportação CSV)
3. INFRAESTRUTURA E SEGURANÇA: Preserve integralmente as credenciais de produção do Supabase (`PROD_SUPABASE_URL` e `PROD_SUPABASE_ANON_KEY`), o suporte a `config.js`, o modo híbrido (Nuvem Supabase + fallback Demo Local em `localStorage`), as flags `dbFlags` e a separação RBAC (Transparência Pública somente leitura vs. Área da Gestão autenticada). NUNCA exponha `service_role` no front-end.
4. IDENTIDADE, TEMA DIA/NOITE, ANIMAÇÃO, VOZ (MUMU), GLOSSÁRIO, PDF E BACKUP: Mantenha intactos:
   - As 3 logos institucionais em Base64 (`BRAND_LOGOS`: Gestão Bumba Meu Boi, AMORCRUSP e Patente/Autoria) no topo e na última página do PDF;
   - O seletor de tema Modo Dia (claro) vs. Modo Noite (preto obsidiana e amarelo ouro `#FBD908`) com botão `#theme-toggle-btn`, persistência em `localStorage` (`cozinha_solidaria_theme`), adaptação de todos os gráficos Chart.js via `getChartTheme()` e blindagem do PDF em papel claro;
   - A animação vetorial de abertura do boi (`#bull-intro-splash` e `#bull-intro-svg`) com replay ao clicar na logo pessoal e oculta no `@media print`;
   - O Assistente de Voz "Mumu" (`#voice-assistant-dock`, Web Speech API, palavra de ativação `"Mumu"`, comando para dispensar da tela e atalho `Alt+V`) sincronizado com eventuais novas funcionalidades;
   - O Dicionário Interativo (`GLOSSARY_TERMS` + botões `.info-i-btn`) — se adicionar qualquer nova sigla, indicador ou conceito, registre o verbete correspondente em `GLOSSARY_TERMS` e insira `infoBtn('chave')` no rótulo;
   - O gerador de Relatório Executivo PDF multi-página dinâmico (seletor de 5 recortes, 8 narrativas com paginador automático, gráficos SVG vetoriais e capítulo da Aba 9) e o modal de Backup Completo (`.JSON` e `.CSVs`).
5. TRANSPARÊNCIA METODOLÓGICA E RIGOR ESTATÍSTICO/CONTÁBIL: Nunca use "atalhos sintéticos", números fabricados ou premissas ocultas. Toda simulação, indicador ou cálculo deve declarar suas premissas de forma legível ao público e derivar diretamente dos dados reais lançados nas abas.
6. BANCO DE DADOS: Faça alterações exclusivamente no front-end sempre que possível (usando `configuracoes` JSONB ou colunas existentes). Se for estritamente necessário alterar o banco Supabase, entregue um script SQL incremental separado (`ALTER TABLE ... ADD COLUMN IF NOT EXISTS` / `CREATE TABLE IF NOT EXISTS`) sem apagar ou sobrescrever dados existentes, e mantenha degradação graciosa via `dbFlags`.
```
