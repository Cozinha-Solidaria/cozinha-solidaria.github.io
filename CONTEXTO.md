# Contexto Técnico — Cozinha Solidária (AMORCRUSP)

Use este arquivo junto com o `index.html` atual sempre que iniciar uma nova conversa para evoluir o aplicativo.

## 1. Arquitetura (Fase 3 — Consolidada v3)

* **Front-end:** arquivo único `index.html` hospedado no GitHub Pages (`https://cozinha-solidaria.github.io/`), com suporte opcional a `config.js` (`window.COZINHA_CONFIG` / `window.APP_CONFIG`) para isolar credenciais e folha `@media print` (`@page { size: A4 portrait; margin: 0; }`) para geração de **Relatório Executivo da Edição em PDF (5 páginas A4)** com pré-visualização na tela e 4 gráficos vetoriais em SVG.

* **Identidade Visual & Logos Embutidas (`BRAND_LOGOS`):** as três marcas oficiais (**Gestão Bumba Meu Boi**, **AMORCRUSP** e **Logo Pessoal / Patente & Autoria**) estão embutidas diretamente em Base64 (PNG com fundo transparente) no `index.html`, dispensando arquivos de imagem externos no repositório:
  * **Topo do site (`#institutional-top-bar`):** faixa superior em `#1C1917` com friso terracota (`#C85A32`) exibindo as três logos harmonizadas lado a lado, fora do comportamento *sticky* e oculta automaticamente na impressão (`@media print`).
  * **Relatório PDF (Página 05):** chancela institucional no mesmo padrão visual (`#1C1917` + `#C85A32`) posicionada na base da última página, logo acima do rodapé numerado, unificando a autoria entre o painel web e o dossiê impresso.

* **Bibliotecas (CDN):** Tailwind CSS, Chart.js v4, Lucide Icons e Supabase JS v2.

* **Back-end (BaaS):** Supabase (PostgreSQL, Auth, Storage e Triggers).

* **Modo Híbrido e Tolerante:** conecta ao Supabase quando `SUPABASE_URL` e `SUPABASE_ANON_KEY` estão configurados; cai em Demo Local (`localStorage`) apenas em caso de falha ou ausência de credenciais. Suporta degradação graciosa caso colunas/tabelas de migrações novas ainda não existam.

* **Manutenção Automática:** GitHub Actions (`.github/workflows/keep-alive.yml`) faz ping a cada 3 dias para evitar pausa do plano gratuito.

### Abas Existentes (8 Abas)

1. **Controle Global:** registro de edições, duração (`tempo_operacao_min`), vínculo com dados da expedição (pico, horário de pico e público veg), cálculo automático de Demanda Total e Custo/Pessoa, upload de comprovante fiscal, importação CSV e botão **`📄 PDF`** por edição (abre o gerador de Dossiê Executivo de 5 páginas A4 com pré-visualização e salvamento de notas qualitativas).

2. **Custos & SROI:** Curva de Custos Fixos vs. Variáveis ($CT = CF + CVu \cdot Q$), Curva de Diluição Unitária, Simulador de Escala e Custo Econômico / Retorno Social (SROI com MOD Voluntária).

3. **Modelos Preditivos:** Seletor Automático do Modelo Campeão (*Auto-Forecast*), MQO (com variáveis dinâmicas e simulador), Suavização Exponencial Simples (SES) e Exponencial Avançada (Holt). Inclui controle de **burn-in** (`0`, `2`, `3`), seleção de janela (*Série Completa*, *Últimas 8*, *Excluir Quebras*), marcação de **Quebra Estrutural** (`⚡`) com *dummy* opcional e painel expansível sob demanda de **Diagnósticos Econométricos** ($R^2$ ajustado, Teste $F$, p-valores exatos via Student-$t$ e $F$, AIC/BIC e alertas de *overfitting*).

4. **Ficha de Estoque:** controle de Dispensa e Geladeira com filtros, pills editáveis inline e alertas de validade.

5. **Equipamentos & CAPEX:** matriz de prioridade (Frequência $\times$ Impacto $\times$ Custo), Top 3 próximas compras e botão rápido `+1 Gargalo`.

6. **Auditoria:** visualização somente leitura da Trilha de Auditoria imutável (Audit Trail) com filtros por módulo/ação e modal de comparação **Antes vs. Depois**.

7. **Receitas & Compras (BOM):** catálogo de Fichas Técnicas (`receitas_padrao`), calibrador de **Proporção Áurea** (Água:Arroz, Arroz:Feijão, Cota Vegetariana e Margem de Segurança), cruzamento automático com o estoque (gerando lista de compras líquida e ignorando alho triturado quando a receita pede alho in natura) e exportação formatada para WhatsApp.

8. **Operação & BPMN:**

   * **Checklist BPMN Interativo + Cronômetro:** segue as 5 raias do fluxo operacional (19 etapas: *Organização*, *Compras*, *Cocção*, *Expedição* e *Limpeza Final*), encerrando a Cocção diretamente em *"Posicionar as comidas feitas para a expedição"* (decisão da Sala de Espelhos removida) e com cronômetro persistente comparado ao tempo padrão de 180 min.

   * **Contador de Expedição Mobile (`+1 Prato`):** botões grandes (`+1 Prato Padrão` e `+1 Vegetariano`), Modo Tela Cheia para celular, marcação de divulgação, cálculo automático de **Horário de Pico** (janela deslizante de 10 min), histograma de fluxo e preenchimento direto do Controle Global.

### Relatório Executivo em PDF (5 Páginas A4 Diagramadas)

* **Página 1:** Capa Editorial, identificação da edição, 4 KPIs de destaque (incluindo estimativa pela curva se o caixa estiver pendente) e sumário estruturado.

* **Página 2:** Scorecard comparativo (Edição vs. Média Histórica/Meta 180 min), narrativa em 2 colunas (*Mise en Place/Cocção* e *Expedição/Fluxo*) e Gráfico SVG de Demanda vs. Custo/Pessoa.

* **Página 3:** Curva de Custos ($CT = CF + CVu \cdot Q$), Gráfico SVG de Diluição Unitária, tabela comparativa completa de SROI (Edição + Consolidado Histórico) e Gráfico SVG empilhado (Caixa + MOD vs. Mercado).

* **Página 4:** Torneio de Modelos (MQO vs. SES vs. Holt), Gráfico SVG de Previsão com Banda IC 95%, Output Econométrico do MQO ($R^2$ ajustado, Teste $F$, p-valores, AIC/BIC), Matriz de Cenários e Dimensionamento via Proporção Áurea.

* **Página 5:** Diagnóstico de Gargalos, Top 6 prioridades de CAPEX, Radar de Estoque Crítico (alertas de validade), Conclusão Executiva editável, selo de Governança (Trilha de Auditoria) e **Chancela Institucional Unificada** com as 3 logos (`BRAND_LOGOS`) na base da página.

## 2. Schema do Banco de Dados (Supabase / PostgreSQL)

### Tabela `public.edicoes`

* `id` (bigint, PK, identity)

* `data` (date, not null)

* `local` (text, default `'3° andar do Bloco G'`)

* `cardapio` (text, not null)

* `equipe` (int, not null, >= 0)

* `externos` (int, not null, >= 0)

* `demanda_total` (int, **generated always as** `equipe + externos` stored)

* `custo_total` (numeric(10,2), nullable, >= 0)

* `custo_por_pessoa` (numeric(10,4), **generated always as** `custo_total / (equipe + externos)` stored)

* `tempo_operacao_min` (int, default `180`, > 0) — usado em MOD/SROI e comparação BPMN

* `custo_padrao_unit` (numeric(10,2), default `7.50`)

* `demanda_orcada` (int, default `35`)

* `variaveis_mqo` (jsonb, default `'{"prato_especial": 0, "dia_atipico": 0}'`)

* `comprovante_url` (text, nullable)

* `observacoes` (text, nullable)

* `quebra_estrutural` (boolean, not null, default `false`) — flag para diagnósticos econométricos

* `pico_demanda` (int, nullable, >= 0) — capturado no Contador de Expedição

* `horario_pico` (text, nullable) — horário de pico (janela de 10 min)

* `publico_veg` (int, nullable, >= 0) — porções vegetarianas servidas

* `dados_operacao` (jsonb, default `'{}'`) — metadados da expedição, BPMN e notas qualitativas do Relatório PDF (`responsavel`, `mise_en_place`, `expedicao_notas`, `gargalos_notas`, `conclusao_notas`)

* `created_at` (timestamptz)

### Tabela `public.estoque_itens`

* `id` (bigint, PK, identity)

* `local` (text: `'Dispensa'` | `'Geladeira'`)

* `categoria` (text: `'Descartável'` | `'Essencial'` | `'Perecível'` | `'Temperos'` | `'Outros'`)

* `item` (text, not null)

* `unidades` (int, not null, >= 0)

* `quantidade` (text, nullable)

* `status_uso` (text: `'Aberto'` | `'Fechado'`)

* `validade` (date, nullable)

* `updated_at` (timestamptz)

### Tabela `public.equipamentos_capex`

* `id` (bigint, PK, identity)

* `item` (text, not null)

* `categoria` (text, default `'Utensílios'`)

* `frequencia_requisicao` (int, not null, default `1`, >= 0)

* `impacto` (int, not null, default `3`, between 1 and 5)

* `custo_estimado` (numeric(10,2), not null, default `100.00`, >= 0)

* `status` (text: `'Pendente'` | `'Em Orçamento'` | `'Adquirido'`)

* `justificativa` (text, nullable)

* `created_at`, `updated_at` (timestamptz)

### Tabela `public.receitas_padrao`

* `id` (bigint, PK, identity)

* `nome` (text, not null)

* `descricao` (text, nullable)

* `prato_especial` (boolean, not null, default `false`)

* `usa_arroz_feijao` (boolean, not null, default `false`)

* `ingredientes` (jsonb, not null, default `'[]'`) — array com `{ nome, qtd_por_pessoa, unidade, dieta, custo_unit_ref, estoque_match, is_arroz, is_feijao }`

* `notas_preparo` (text, nullable)

* `created_at`, `updated_at` (timestamptz)

### Tabela `public.audit_log` (Imutável)

* `id` (bigint, PK, identity)

* `tabela` (text, not null)

* `registro_id` (text)

* `acao` (text: `'INSERT'` | `'UPDATE'` | `'DELETE'`)

* `usuario_email` (text, not null, default `'sistema/sql'`)

* `resumo` (text)

* `dados_anteriores` (jsonb)

* `dados_novos` (jsonb)

* `created_at` (timestamptz)

* **Triggers Automáticos:** função `public.fn_registrar_auditoria()` (`security definer`) anexada às 5 tabelas operacionais (`edicoes`, `estoque_itens`, `equipamentos_capex`, `receitas_padrao` e `configuracoes`).

### Tabela `public.configuracoes`

* `chave` (text, PK): `'mqo_variaveis'`, `'custo_padrao_default'`, `'sroi_params'` e `'proporcao_aurea'`

* `valor` (jsonb):

  * `mqo_variaveis`: `[{"key": "prato_especial", "label": "Prato Especial"}, {"key": "dia_atipico", "label": "Dia Atípico"}]`

  * `custo_padrao_default`: `7.50`

  * `sroi_params`: `{"taxa_hora_mod": 15.00, "valor_refeicao_mercado": 20.00}`

  * `proporcao_aurea`: `{"agua_por_arroz": 2.3, "arroz_g_pessoa": 90, "arroz_por_feijao": 2.0, "cota_veg_pct": 15, "cota_veg_min": 3, "margem_seguranca_pct": 10}`

* `updated_at` (timestamptz)

### Storage

* Bucket público `comprovantes` (leitura para `anon` e `authenticated`; upload/update/delete apenas para `authenticated`).

## 3. Segurança (RLS e Permissões)

* `SELECT` liberado para `anon` e `authenticated` nas 6 tabelas (Transparência Pública).

* `INSERT`, `UPDATE` e `DELETE` liberados apenas para `authenticated` nas 5 tabelas operacionais (`edicoes`, `estoque_itens`, `equipamentos_capex`, `receitas_padrao`, `configuracoes`).

* `audit_log` possui **apenas `SELECT`** via API (sem políticas nem `GRANT` de escrita/exclusão; gravações ocorrem exclusivamente pelo trigger `security definer`).

* `GRANT`s explícitos no schema `public` e sequences aplicados para evitar erro `401`.

* Cadastro público (`Allow new users to sign up`) desativado no Supabase Auth.

* **Regra crítica:** nunca colocar a chave `service_role` no front-end ou no GitHub.

## 4. Regras para Evolução ("Vibecoding")

1. **Nunca usar `DROP TABLE` ou `TRUNCATE`** em migrações futuras — sempre gerar scripts incrementais com `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` ou `CREATE TABLE IF NOT EXISTS`.

2. **Não enviar valores para colunas geradas** (`demanda_total` e `custo_por_pessoa`) em comandos `INSERT` ou `UPDATE`.

3. **Preservar as chaves `prato_especial` e `dia_atipico`** em `configuracoes.mqo_variaveis` para manter compatibilidade com o histórico de 2026.

4. **Manter a separação de permissões:** elementos de escrita só ficam visíveis/ativos quando `isGestao()` retorna `true`.

5. **Preservar `BRAND_LOGOS`, `#institutional-top-bar` e a chancela da Página 05** ao gerar novas versões do `index.html`.

6. **Ao criar novas tabelas operacionais:** sempre incluir políticas RLS (leitura pública, escrita autenticada), `GRANT`s explícitos e anexar o trigger `fn_registrar_auditoria()`.

## 5. Prompt Modelo para Próximas Conversas

> "Estou anexando o `index.html` atual em produção e o `CONTEXTO.md`. Quero implementar [descrever a funcionalidade]. Mantenha a integração com o Supabase, o modo Transparência Pública vs. Gestão logada, as três logos institucionais (`BRAND_LOGOS`) e não quebre nenhuma das 8 abas existentes. Se precisar alterar o banco, entregue um script SQL incremental sem apagar dados."