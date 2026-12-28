# Cozinha Solidária — AMORCRUSP | Painel de Gestão & Inteligência

Sistema web gratuito, transparente e compartilhado para gestão operacional, controle econômico-financeiro, previsão estatística de demanda, estoque, planejamento de compras e memória institucional da **Cozinha Solidária do CRUSP**.

- **Site oficial:** https://cozinha-solidaria.github.io/
- **Hospedagem:** GitHub Pages (repositório `cozinha-solidaria/cozinha-solidaria.github.io`)
- **Banco de dados, Login, Storage e Auditoria:** Supabase (PostgreSQL + Auth + Storage + Triggers)

---

## Funcionalidades (Fase 3 — Consolidada)

1. **Controle Global:** registro de edições (data, local, cardápio, equipe, externos, duração em minutos, custo total e comprovante fiscal), com cálculo automático de Demanda Total e Custo Real por Pessoa, vínculo com dados da expedição (pico e público vegetariano), importação CSV e botão **`📄 PDF`** para gerar o **Dossiê Executivo de 5 páginas A4** de cada edição.
2. **Custos & SROI:** estimativa da curva de custos fixos vs. variáveis ($CT = CF + CVu \cdot Q$), curva de diluição unitária por escala, simulador de volume e painel de **Custo Econômico & Retorno Social (SROI)** valorizando as horas de trabalho voluntário (MOD).
3. **Modelos Preditivos & Econometria:** Seletor Automático do Modelo Campeão (*Auto-Forecast*) comparando **MQO** (Mínimos Quadrados Ordinários), **Suavização Exponencial Simples (SES)** e **Exponencial Avançada (Holt)** com Intervalo de Confiança de 95%. Inclui controle de *burn-in*, seleção de janela, marcação de **Quebra Estrutural** (`⚡`) e painel sob demanda de **Diagnósticos Econométricos** ($R^2$ ajustado, Teste $F$, p-valores exatos, AIC/BIC e alertas de *overfitting*).
4. **Ficha de Estoque:** controle de itens na Dispensa e Geladeira com filtros por local, categoria, status de uso, edição rápida inline e alertas de validade.
5. **Equipamentos & CAPEX:** matriz de prioridade (Frequência $\times$ Impacto $\times$ Custo estimado), ranking Top 3 de próximas compras e botão rápido **`+1 Gargalo`** para embasar pedidos de verba.
6. **Auditoria (Audit Trail):** trilha imutável e automática (via *triggers* no PostgreSQL) que registra toda inclusão, edição e exclusão feita no sistema, com filtros por módulo/ação e comparação **Antes vs. Depois**.
7. **Receitas & Compras (BOM):** catálogo de Fichas Técnicas padrão integrado à previsão de demanda e calibrado pela **Proporção Áurea** (Água:Arroz, Arroz:Feijão, Cota Vegetariana e Margem de Segurança). Cruza automaticamente os ingredientes com a Ficha de Estoque para gerar a lista de compras líquida pronta para copiar no WhatsApp.
8. **Operação & BPMN:**
   - **Checklist BPMN & Cronômetro:** fluxo interativo das 5 raias operacionais (19 etapas: *Organização*, *Compras*, *Cocção*, *Expedição* e *Limpeza Final*) com cronômetro comparado ao tempo padrão de 180 min.
   - **Contador de Expedição Mobile (`+1 Prato`):** interface de toque rápido (com Modo Tela Cheia para celular) para pratos padrão e vegetarianos, cálculo automático de **Horário de Pico** (janela de 10 min), histograma de fluxo e preenchimento direto da ficha no Controle Global.

---

## Como usar no dia a dia

- **Modo Transparência Pública (sem login):** qualquer morador ou visitante visualiza todos os dados, gráficos, previsões, cupons fiscais, trilha de auditoria e pode gerar o **Relatório PDF** em modo **somente leitura**.
- **Modo Gestão (com login):** clique em **Área da Gestão** no topo do site e entre com o e-mail e senha cadastrados no Supabase para liberar lançamentos, edições, exclusões, upload de comprovantes e gestão de receitas/CAPEX.
- **Relatório Executivo em PDF (5 páginas A4):** clique em **Relatório PDF** no cabeçalho (ou em **`📄 PDF`** em qualquer linha do Controle Global), revise ou edite as notas qualitativas, use **Pré-visualizar** para conferir as 5 páginas diagramadas com gráficos vetoriais e salve em PDF (com margens em *Nenhum* e *Gráficos de plano de fundo* ativado).
- **Backup Completo:** clique em **Backup** no cabeçalho para baixar todos os dados em `.json` integral ou `.csv` (pronto para Excel).

---

## Manual de Passagem de Gestão

Para transferir o controle do sistema para a próxima coordenação sem alterar o código:

1. **GitHub (Organização `cozinha-solidaria`):**
   - Acesse a aba **People** da organização e adicione o usuário GitHub dos novos coordenadores como *Owners*.
2. **Supabase (Contas de Acesso):**
   - Acesse o projeto no painel do Supabase → **Authentication → Users**.
   - Clique em **Add user → Create new user** (marque *Auto Confirm User*) para criar o acesso da nova gestão e remova acessos antigos.
3. **Travas de Segurança (NUNCA alterar):**
   - Mantenha **Allow new users to sign up** desativado em **Authentication → Sign In / Providers**.
   - **Nunca** cole a chave `service_role` (secreta) no `index.html`, no `config.js` ou em qualquer arquivo do GitHub. Apenas a chave pública `anon` pode ficar no front-end, pois o banco é protegido por *Row Level Security (RLS)*.

---

## Manutenção Automática e Evolução

- **Anti-Pausa do Supabase:** o arquivo `.github/workflows/keep-alive.yml` executa uma leitura leve no Supabase a cada 3 dias via GitHub Actions para impedir que o banco gratuito entre em pausa por inatividade. Os segredos `SUPABASE_URL` e `SUPABASE_ANON_KEY` ficam salvos em **Settings → Secrets and variables → Actions**.
- **Documentação Técnica:** para evoluir o sistema no futuro sem quebrar tabelas ou dados existentes, consulte o arquivo **`CONTEXTO.md`** neste repositório.