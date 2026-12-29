# CONTEXTO.md — Painel Cozinha Solidária (AMORCRUSP)

> **Última atualização:** 28 de dezembro de 2026  
> **Produção (GitHub Pages):** `https://cozinha-solidaria.github.io`  
> **Repositório:** `cozinha-solidaria/cozinha-solidaria.github.io`  
> **Arquitetura:** Single-File App (`index.html` autocontido com HTML + CSS/Tailwind + JS + Logos em Base64) conectado ao **Supabase** (PostgreSQL + Auth + Storage), com fallback automático para **Demo Local** (`localStorage`).

---

## 1. Propósito e Identidade Institucional

O sistema centraliza a gestão operacional, financeira, estatística e de prestação de contas da **Cozinha Solidária da AMORCRUSP** (Associação de Moradores do CRUSP — USP Butantã).

* **Identidade visual:** paleta *cream* (`#FAF8F5`), *terracotta* (`#C85A32`) e *olive* (`#2F6F4E`), tipografia *Plus Jakarta Sans* + *Inter*.
* **3 Logos Institucionais embutidas (`BRAND_LOGOS` em Base64):**
  1. **Gestão Bumba Meu Boi**
  2. **AMORCRUSP**
  3. **Patente & Autoria do Sistema**
  * Exibidas na faixa superior (`#institutional-top-bar`) e na chancela oficial da página 05 do Relatório PDF.
* **Separação de Perfis (RBAC):**
  * **Transparência Pública (Somente Leitura):** padrão para qualquer visitante; exibe todos os dados, gráficos, simulações locais, dicionário, backup e geração de PDF, ocultando formulários de escrita e ações destrutivas.
  * **Área da Gestão (Autenticada via Supabase Auth):** libera criação/edição/exclusão de edições, estoque, equipamentos CAPEX, receitas padrão, parâmetros de SROI/Proporção Áurea, variáveis MQO e upload de comprovantes fiscais.

---

## 2. Infraestrutura em Nuvem (Supabase)

* **Project URL:** `https://eyxdlqepqiaagvrkahcj.supabase.co`
* **Credenciais:** suporta `config.js` externo (`window.COZINHA_CONFIG`) com fallback embutido para a `anon public key` de produção.
* **Tabelas principais:**
  * `edicoes` — histórico global de domingos (data, local, cardápio, equipe, externos, custo_total, tempo_operacao_min, variaveis_mqo, comprovante_url, quebra_estrutural, pico_demanda, horario_pico, publico_veg, dados_operacao).
  * `estoque_itens` — ficha de dispensa e geladeira (78 itens iniciais, validade, status Aberto/Fechado).
  * `equipamentos_capex` — matriz de gargalos e investimentos em equipamentos duráveis (10 itens iniciais).
  * `receitas_padrao` — catálogo de fichas técnicas / BOM (5 receitas iniciais).
  * `configuracoes` — parâmetros persistidos (`mqo_variaveis`, `custo_padrao_default`, `sroi_params`, `proporcao_aurea`).
  * `audit_log` — trilha de auditoria automática e imutável (populada por triggers no PostgreSQL no modo Nuvem ou localmente no modo Demo).
* **Storage:** bucket `comprovantes` para upload de fotos/PDFs de cupons fiscais.
* **Tolerância a migrações:** o front-end possui `dbFlags` que degradam graciosamente caso alguma coluna/tabela de fases posteriores ainda não exista no banco.

---

## 3. Estrutura das 8 Abas do Painel

1. **Controle Global (`tab-global`):** KPIs acumulados (Refeições Servidas, Gasto Acumulado, Custo Médio Ponderado por Prato, Média da Equipe), formulário de lançamento com prévia ao vivo, importação CSV, gráfico combinado (Demanda × Custo/Pessoa), tabela pesquisável com anexo de cupom fiscal e atalho direto para PDF da edição.
2. **Custos & SROI (`tab-custos`):**
   * **Bloco A — Curva de Custos & Escala:** regressão linear `CT = CF + CVu · Q`, filtro opcional para ignorar baixas escalas (`< 20` pessoas), gráfico de Custo Total, Curva de Diluição Unitária (`CF/Q + CVu`) e Simulador de Escala (10 a 70 pessoas).
   * **Bloco B — Trabalho Voluntário & SROI:** parâmetros editáveis (`taxa_hora_mod` e `valor_refeicao_mercado`), cálculo de MOD Voluntária, Custo Econômico Total, Multiplicador (Alavancagem), índice SROI, Economia vs. Mercado, gráfico empilhado e tabela editável de duração por edição.
3. **Modelos Preditivos (`tab-preditivo`):**
   * **Auto-Forecast (Modelo Campeão):** compara automaticamente **MQO**, **SES ($\alpha$)** e **Holt ($\alpha, \beta$)** pelo menor **RMSE** (com suporte a *burn-in* de 0, 2 ou 3 edições).
   * **Controles:** janela temporal (Série Completa, Últimas 8, Excluir Quebras Estruturais) e variável dummy de quebra estrutural no MQO.
   * **Diagnósticos Econométricos Sob Demanda:** $R^2$, $R^2$ Ajustado, Teste $F$ e $p$-valor global, AIC/BIC, tabela de coeficientes com erro-padrão, estatística $t$ e $p$-valor exatos (Student-$t$ e distribuição $F$ via função Beta incompleta), alerta de *overfitting* (graus de liberdade) e detector de quebra de regime.
   * **Simulador MQO & Matriz 0/1:** gestão de variáveis explicativas customizadas e marcação de quebras (`⚡`).
4. **Ficha de Estoque (`tab-estoque`):** controle de Dispensa e Geladeira com filtros por local, categoria, status e alertas de validade (vencidos e $\le 30$ dias), ordenação por coluna e ajuste rápido de unidades (`−` / `+`).
5. **Equipamentos & CAPEX (`tab-capex`):** matriz de prioridade por **Score = Frequência × Impacto (1–5)**, botão `+1 Gargalo`, gráfico de bolhas (Frequência × Impacto × Custo), ranking Top 3 Próximas Compras e controle de status (*Pendente*, *Em Orçamento*, *Adquirido*).
6. **Auditoria (`tab-auditoria`):** trilha de auditoria somente leitura com filtros por módulo, ação (`INSERT`, `UPDATE`, `DELETE`) e busca, além de modal de *diff* (Antes × Depois).
7. **Receitas & Compras (`tab-receitas`):** planejador **BOM** integrado à previsão campeã (Cenário Base e Teto Seguro 95%), calibrador de **Proporção Áurea** (Água:Arroz, Arroz:Feijão, g/pessoa, Cota Veg %, Mínimo Veg, Margem de Segurança %), cruzamento automático com a Ficha de Estoque (ignorando *alho triturado* quando a receita pede *alho in natura*) e exportação formatada para **WhatsApp**.
8. **Operação & BPMN (`tab-operacao`):**
   * **Checklist BPMN & Cronômetro (180 min):** 5 etapas (19 tarefas) com barra de progresso, cronômetro persistido em `localStorage` e envio direto da duração para a aba Controle Global.
   * **Contador de Expedição Mobile:** botões gigantes `+1 Prato Padrão` e `+1 Vegetariano`, modo tela cheia, marcação de divulgação nos grupos, cálculo automático de **Horário de Pico (janela deslizante de 10 min)**, histograma de chegada e envio direto para a ficha da edição.

---

## 4. Sistema de Dicionário Interativo (Glossário) — *Adicionado em 28/12/2026*

Implementado integralmente no front-end (`index.html`), **sem necessidade de alteração no banco Supabase**:

* **Botões `"i"` contextuais (46 pontos nas 8 abas):** ícone circular `.info-i-btn` (e variante `.info-i-btn--light` para fundos escuros/coloridos) ao lado de siglas e termos técnicos, contábeis, estatísticos e operacionais.
* **Overlay com fundo embaçado + card temático colorido (`#glossary-overlay`):**
  * **Verde Oliva (`social`):** Impacto Social & SROI.
  * **Terracota (`custos`):** Contabilidade & Custos.
  * **Azul-Petróleo (`estatistica`):** Estatística & Previsão.
  * **Âmbar Escuro (`operacao`):** Operação, Compras & Governança.
* **Estrutura de cada verbete (31 termos em `GLOSSARY_TERMS`):** nome por extenso, explicação em linguagem acessível, fórmula, exemplo prático com números reais da Cozinha Solidária, bloco de *Ponto de atenção* (quando aplicável, ex.: diferença entre SROI em caixa, Multiplicador e SROI Econômico) e chips clicáveis de termos relacionados.
* **Índice Pesquisável:** botão **`Dicionário`** no cabeçalho principal e atalho *"Ver dicionário completo (31)"* dentro de cada card, com busca em tempo real e filtro por categoria.
* **Acessibilidade e Impressão:** fechamento por `Esc`, clique no fundo ou botão *"Entendi"*; oculto automaticamente no `@media print`.

---

## 5. Relatório Executivo em PDF & Backup

* **Relatório PDF Diagramado (5 páginas A4):**
  * **Pág. 01:** Capa editorial com cardápio, 4 Big KPIs e sumário.
  * **Pág. 02:** Scorecard operacional, narrativa editável (Mise en Place + Expedição) e gráfico vetorial SVG de Demanda × Custo.
  * **Pág. 03:** Curva de Custos, SROI da Edição + Histórico e 2 gráficos SVG (Diluição + Composição Econômica).
  * **Pág. 04:** Torneio de Modelos Preditivos, gráfico SVG com Banda IC 95%, output econométrico completo do MQO, matriz de cenários e dimensionamento pela Proporção Áurea.
  * **Pág. 05:** Diagnóstico de gargalos, Top 6 CAPEX, Radar de Estoque Crítico, conclusão, trilha de auditoria e chancela oficial com as 3 logos.
* **Backup Completo (`openBackupModal`):** exportação em `.JSON` integral e 4 arquivos `.CSV` (Edições, Estoque, CAPEX e Auditoria) com UTF-8 BOM.

---

## 6. Diretrizes para Próximas Evoluções

* Manter a regra de **arquivo único (`index.html`)** para deploy direto no GitHub Pages sem etapa de build.
* Preservar as credenciais e o comportamento híbrido (Supabase + Demo Local) e nunca expor `service_role` no front-end.
* Ao adicionar novas siglas ou indicadores, registrar o verbete correspondente em `GLOSSARY_TERMS` e inserir o botão `infoBtn('chave')` no rótulo.