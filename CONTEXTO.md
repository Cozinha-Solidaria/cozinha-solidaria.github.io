# Contexto Técnico — Cozinha Solidária (AMORCRUSP)

Use este arquivo junto com o `index.html` atual sempre que iniciar uma nova conversa para evoluir o aplicativo.

## 1. Arquitetura
- **Front-end:** arquivo único `index.html` hospedado no GitHub Pages (`https://cozinha-solidaria.github.io/`).
- **Bibliotecas (CDN):** Tailwind CSS, Chart.js v4, Lucide Icons e Supabase JS v2.
- **Back-end (BaaS):** Supabase (PostgreSQL, Auth e Storage).
- **Modo Híbrido:** conecta ao Supabase quando `SUPABASE_URL` e `SUPABASE_ANON_KEY` estão configurados; cai em Demo Local (`localStorage`) apenas em caso de falha ou ausência de credenciais.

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

### Tabela `public.configuracoes`
- `chave` (text, PK): `'mqo_variaveis'` e `'custo_padrao_default'`
- `valor` (jsonb):
  - `mqo_variaveis`: `[{"key": "prato_especial", "label": "Prato Especial"}, {"key": "dia_atipico", "label": "Dia Atípico"}]`
  - `custo_padrao_default`: `7.50`
- `updated_at` (timestamptz)

### Storage
- Bucket público `comprovantes` (leitura para `anon` e `authenticated`; upload/update/delete apenas para `authenticated`).

## 3. Segurança (RLS)
- `SELECT` liberado para `anon` e `authenticated` nas 3 tabelas (Transparência Pública).
- `INSERT`, `UPDATE` e `DELETE` liberados apenas para `authenticated` (Área da Gestão).
- Cadastro público (`Allow new users to sign up`) desativado no Supabase Auth.

## 4. Regras para Evolução ("Vibecoding")
1. **Nunca usar `DROP TABLE` ou `TRUNCATE`** em migrações futuras — sempre gerar scripts incrementais com `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` ou `CREATE TABLE IF NOT EXISTS`.
2. **Não enviar valores para colunas geradas** (`demanda_total` e `custo_por_pessoa`) em comandos `INSERT` ou `UPDATE`.
3. **Preservar as chaves `prato_especial` e `dia_atipico`** em `configuracoes.mqo_variaveis` para manter compatibilidade com o histórico de 2026.
4. **Manter a separação de permissões:** elementos de escrita só ficam visíveis/ativos quando `isGestao()` retorna `true`.

## 5. Prompt Modelo para Próximas Conversas
> "Estou anexando o `index.html` atual em produção e o `CONTEXTO.md`. Quero implementar [descrever a funcionalidade]. Mantenha a integração com o Supabase, o modo Transparência Pública vs. Gestão logada e não quebre nenhuma das 4 abas existentes. Se precisar alterar o banco, entregue um script SQL incremental sem apagar dados."