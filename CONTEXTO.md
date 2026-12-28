# Contexto Técnico — Cozinha Solidária (AMORCRUSP)

Use este arquivo junto com o `index.html` atual sempre que iniciar uma nova conversa para evoluir o aplicativo.

## 1. Arquitetura (Fase 2 — Em Produção)
- **Front-end:** arquivo único `index.html` hospedado no GitHub Pages (`https://cozinha-solidaria.github.io/`), com suporte opcional a `config.js` (`window.COZINHA_CONFIG` / `window.APP_CONFIG`) para isolar credenciais.
- **Bibliotecas (CDN):** Tailwind CSS, Chart.js v4, Lucide Icons e Supabase JS v2.
- **Back-end (BaaS):** Supabase (PostgreSQL, Auth, Storage e Triggers).
- **Modo Híbrido e Tolerante:** conecta ao Supabase quando `SUPABASE_URL` e `SUPABASE_ANON_KEY` estão configurados; cai em Demo Local (`localStorage`) apenas em caso de falha ou ausência de credenciais.
- **Manutenção Automática:** GitHub Actions (`.github/workflows/keep-alive.yml`) faz ping a cada 3 dias para evitar pausa do plano gratuito.

### Abas Existentes (6 Abas)
1. **Controle Global:** registro de edições, duração (`tempo_operacao_min`), cálculo automático de Demanda Total e Custo/Pessoa, upload de comprovante fiscal e importação CSV.
2. **Custos & SROI:** Curva de Custos Fixos vs. Variáveis ($CT = CF + CVu \cdot Q$), Curva de Diluição Unitária, Simulador de Escala e Custo Econômico / Retorno Social (SROI com MOD Voluntária). *(Substituiu a antiga aba de análise de variações).*
3. **Modelos Preditivos:** MQO (com variáveis dinâmicas e simulador), Suavização Exponencial Simples (SES) e Exponencial Avançada (Holt), com IC 95%, RMSE e $R^2$.
4. **Ficha de Estoque:** controle de Dispensa e Geladeira com filtros, pills editáveis inline e alertas de validade.
5. **Equipamentos & CAPEX:** matriz de prioridade (Frequência $\times$ Impacto $\times$ Custo), Top 3 próximas compras e botão rápido `+1 Gargalo`.
6. **Auditoria:** visualização somente leitura da Trilha de Auditoria imutável (Audit Trail) com filtros por módulo/ação e modal de comparação **Antes vs. Depois**.

---

## 2. Schema do Banco de Dados (Supabase / PostgreSQL)

### Tabela `public.edicoes`
- `id` (bigint, PK, identity)
- `data` (date, not null)
- `local` (text, default `'3° andar do Bloco G'`)
- `cardapio` (text, not null)
- `equipe` (int, not null, >= 0)
- `externos` (int, not null, >= 0)
- `demanda_total` (int, **generated always as** `equipe + externos` stored)
- `custo_total` (numeric(10,2), nullable, >= 0)
- `custo_por_pessoa` (numeric(10,4), **generated always as** `custo_total / (equipe + externos)` stored)
- `tempo_operacao_min` (int, default `180`, > 0) — usado no cálculo de horas voluntárias (MOD/SROI)
- `custo_padrao_unit` (numeric(10,2), default `7.50`)
- `demanda_orcada` (int, default `35`)
- `variaveis_mqo` (jsonb, default `'{"prato_especial": 0, "dia_atipico": 0}'`)
- `comprovante_url` (text, nullable)
- `observacoes` (text, nullable)
- `created_at` (timestamptz)

### Tabela `public.estoque_itens`
- `id` (bigint, PK, identity)
- `local` (text: `'Dispensa'` | `'Geladeira'`)
- `categoria` (text: `'Descartável'` | `'Essencial'` | `'Perecível'` | `'Temperos'` | `'Outros'`)
- `item` (text, not null)
- `unidades` (int, not null, >= 0)
- `quantidade` (text, nullable)
- `status_uso` (text: `'Aberto'` | `'Fechado'`)
- `validade` (date, nullable)
- `updated_at` (timestamptz)

### Tabela `public.equipamentos_capex`
- `id` (bigint, PK, identity)
- `item` (text, not null)
- `categoria` (text, default `'Utensílios'`)
- `frequencia_requisicao` (int, not null, default `1`, >= 0)
- `impacto` (int, not null, default `3`, between 1 and 5)
- `custo_estimado` (numeric(10,2), not null, default `100.00`, >= 0)
- `status` (text: `'Pendente'` | `'Em Orçamento'` | `'Adquirido'`)
- `justificativa` (text, nullable)
- `created_at`, `updated_at` (timestamptz)

### Tabela `public.audit_log` (Imutável)
- `id` (bigint, PK, identity)
- `tabela` (text, not null)
- `registro_id` (text)
- `acao` (text: `'INSERT'` | `'UPDATE'` | `'DELETE'`)
- `usuario_email` (text, not null, default `'sistema/sql'`)
- `resumo` (text)
- `dados_anteriores` (jsonb)
- `dados_novos` (jsonb)
- `created_at` (timestamptz)
- **Triggers Automáticos:** função `public.fn_registrar_auditoria()` (`security definer`) anexada às tabelas `edicoes`, `estoque_itens`, `equipamentos_capex` e `configuracoes`.

### Tabela `public.configuracoes`
- `chave` (text, PK): `'mqo_variaveis'`, `'custo_padrao_default'` e `'sroi_params'`
- `valor` (jsonb):
  - `mqo_variaveis`: `[{"key": "prato_especial", "label": "Prato Especial"}, {"key": "dia_atipico", "label": "Dia Atípico"}]`
  - `custo_padrao_default`: `7.50`
  - `sroi_params`: `{"taxa_hora_mod": 15.00, "valor_refeicao_mercado": 20.00}`
- `updated_at` (timestamptz)

### Storage
- Bucket público `comprovantes` (leitura para `anon` e `authenticated`; upload/update/delete apenas para `authenticated`).

---

## 3. Segurança (RLS e Permissões)
- `SELECT` liberado para `anon` e `authenticated` nas 5 tabelas (Transparência Pública).
- `INSERT`, `UPDATE` e `DELETE` liberados apenas para `authenticated` nas 4 tabelas operacionais (`edicoes`, `estoque_itens`, `equipamentos_capex`, `configuracoes`).
- `audit_log` possui **apenas `SELECT`** via API (sem políticas nem `GRANT` de escrita/exclusão; gravações ocorrem exclusivamente pelo trigger `security definer`).
- `GRANT`s explícitos no schema `public` e sequences aplicados para evitar erro `401`.
- Cadastro público (`Allow new users to sign up`) desativado no Supabase Auth.
- **Regra crítica:** nunca colocar a chave `service_role` no front-end ou no GitHub.

---

## 4. Regras para Evolução ("Vibecoding")
1. **Nunca usar `DROP TABLE` ou `TRUNCATE`** em migrações futuras — sempre gerar scripts incrementais com `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` ou `CREATE TABLE IF NOT EXISTS`.
2. **Não enviar valores para colunas geradas** (`demanda_total` e `custo_por_pessoa`) em comandos `INSERT` ou `UPDATE`.
3. **Preservar as chaves `prato_especial` e `dia_atipico`** em `configuracoes.mqo_variaveis` para manter compatibilidade com o histórico de 2026.
4. **Manter a separação de permissões:** elementos de escrita só ficam visíveis/ativos quando `isGestao()` retorna `true`.
5. **Ao criar novas tabelas operacionais:** sempre incluir políticas RLS (leitura pública, escrita autenticada), `GRANT`s explícitos e anexar o trigger `fn_registrar_auditoria()`.

---

## 5. Prompt Modelo para Próximas Conversas
> "Estou anexando o `index.html` atual em produção e o `CONTEXTO.md`. Quero implementar [descrever a funcionalidade]. Mantenha a integração com o Supabase, o modo Transparência Pública vs. Gestão logada e não quebre nenhuma das 6 abas existentes. Se precisar alterar o banco, entregue um script SQL incremental sem apagar dados."