# Cozinha Solidária — AMORCRUSP | Painel de Gestão & Inteligência

Sistema web gratuito e compartilhado para gestão operacional, controle de custos, previsão estatística de demanda e controle de estoque da **Cozinha Solidária do CRUSP**.

- **Site oficial:** https://cozinha-solidaria.github.io/
- **Hospedagem:** GitHub Pages (repositório `cozinha-solidaria/cozinha-solidaria.github.io`)
- **Banco de dados, Login e Arquivos:** Supabase (PostgreSQL + Auth + Storage)

---

## Funcionalidades (Fase 1)

1. **Controle Global:** registro de edições (data, local, cardápio, equipe, externos, custo total e comprovante fiscal), com cálculo automático de Demanda Total e Custo Real por Pessoa.
2. **Custo Padrão & Variações:** acompanhamento de Orçado Estático, Orçamento Flexível, Variação de Volume e Variação de Custo/Eficiência (Favorável/Desfavorável).
3. **Modelos Preditivos:** previsão de demanda conectada à base global com **MQO** (Mínimos Quadrados Ordinários), **Suavização Exponencial Simples (SES)** e **Exponencial Avançada (Holt)**, exibindo RMSE, $R^2$ e Intervalo de Confiança de 95%.
4. **Ficha de Estoque:** controle de itens na Dispensa e Geladeira com filtros por local, categoria, status de uso e alertas de validade.

---

## Como usar no dia a dia

- **Modo Transparência Pública (sem login):** qualquer morador ou visitante que abrir o link visualiza todos os dados, gráficos, previsões e cupons fiscais em modo **somente leitura**.
- **Modo Gestão (com login):** clique em **Área da Gestão** no topo do site e entre com o e-mail e senha cadastrados no Supabase para liberar lançamentos, edições, exclusões e upload de comprovantes.
- **Backup:** clique em **Backup Completo** no cabeçalho para baixar todos os dados em `.json` ou `.csv` (pronto para Excel).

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
   - **Nunca** cole a chave `service_role` (secreta) no `index.html` ou em qualquer arquivo do GitHub. Apenas a chave pública `anon` pode ficar no front-end, pois o banco é protegido por *Row Level Security (RLS)*.

---

## Manutenção Automática (Anti-Pausa)

O arquivo `.github/workflows/keep-alive.yml` executa uma leitura leve no Supabase a cada 3 dias via GitHub Actions para impedir que o banco gratuito entre em pausa por inatividade durante férias ou recessos. Os segredos `SUPABASE_URL` e `SUPABASE_ANON_KEY` ficam salvos em **Settings → Secrets and variables → Actions**.