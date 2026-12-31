# Banco de Dados (Supabase) — Liga Pokémon da Nego

Este guia explica, de forma simples e direta, como criar e preparar o banco de dados gratuito da **Liga Pokémon da Nego** no **Supabase**.

Com ele:
- Todos os visitantes veem o **mesmo placar e os mesmos duelos** em qualquer celular ou computador (`index.html`).
- Apenas **você (Admin logado)** consegue alterar equipes, treinadores, pontos, regras, data de estreia, link do WhatsApp e resultados (`admin.html`).
- Tudo o que for alterado fica registrado automaticamente no histórico do torneio.

> [!CAUTION]
> **Regra de segurança nº 1:** nunca coloque a chave **`service_role`** (ou **`sb_secret_...`**) no código do site (`index.html` ou `admin.html`), em repositórios públicos ou em grupos de mensagens. Essa chave ignora todas as travas de segurança.
> No site vão **apenas** a **Project URL** e a chave pública **`anon`** (ou **`sb_publishable_...`**).

---

## 1. O que vai ter no banco de dados

O banco tem **4 tabelas** pensadas para encaixar exatamente no `index.html` aprovado e permitir gerenciar o campeonato inteiro do início ao fim:

### `liga_config` (1 linha fixa — configurações gerais e regras)
Guarda tudo o que controla a liga inteira (`id = 1`):
- `nome_evento`, `nome_curto`, `data_inicio` (`YYYY-MM-DDTHH:mm` ou vazio para `"Em breve"`), `whatsapp_url`, `team_count` (`3` ou `4`), `mostrar_aviso_teste`, `desempate` (`["insignias","liga","pokedex"]`), `pontuacao` (todas as 14 chaves de pontuação e tetos).

### `equipes` (4 linhas fixas: `A`, `B`, `C`, `D`)
Guarda `id`, `ordem`, `nome`, `cor`, `cor_texto`, `crest`, `jogadores` (4 nomes), `pokedex_especies`, `insignias`, `liga_conselho`, `liga_campeao`.

### `duelos` (6 linhas fixas — cobre 3 ou 4 equipes)
Guarda `match_key` (`A-B`, `A-C`, `A-D`, `B-C`, `B-D`, `C-D`), `equipe_a`, `equipe_b`, `data_hora`, `resultado` (`pendente`, `vitoria_a`, `vitoria_b`, `empate`, `cancelado`), `nota`.

### `historico_alteracoes` (diário automático de auditoria)
Registra automaticamente (`INSERT`, `UPDATE`, `DELETE`) o antes e o depois de cada alteração feita em `liga_config`, `equipes` ou `duelos`.

---

## 2. SQL completo e pronto para colar no Supabase

Copie **todo o bloco abaixo**, cole no **SQL Editor** do Supabase e clique em **Run**.

```sql
BEGIN;

CREATE TABLE IF NOT EXISTS public.liga_config (
  id integer PRIMARY KEY DEFAULT 1 CHECK (id = 1),
  schema_version integer NOT NULL DEFAULT 1,
  nome_evento text NOT NULL DEFAULT 'Liga Pokémon da Nego' CHECK (char_length(nome_evento) BETWEEN 1 AND 60),
  nome_curto text NOT NULL DEFAULT 'Liga da Nego' CHECK (char_length(nome_curto) BETWEEN 1 AND 40),
  data_inicio text NOT NULL DEFAULT '' CHECK (data_inicio = '' OR data_inicio ~ '^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2})?$'),
  whatsapp_url text NOT NULL DEFAULT '' CHECK (whatsapp_url = '' OR whatsapp_url ~* '^https?://'),
  team_count integer NOT NULL DEFAULT 3 CHECK (team_count IN (3, 4)),
  mostrar_aviso_teste boolean NOT NULL DEFAULT true,
  desempate jsonb NOT NULL DEFAULT '["insignias","liga","pokedex"]'::jsonb CHECK (jsonb_typeof(desempate) = 'array' AND jsonb_array_length(desempate) > 0),
  pontuacao jsonb NOT NULL DEFAULT '{"pokedexFaixa1Limite":100,"pokedexFaixa1Pts":1,"pokedexFaixa2Limite":200,"pokedexFaixa2Pts":0.5,"pokedexTeto":150,"ginasioPorInsignia":15,"ginasioMaxInsignias":8,"ginasioTeto":120,"ligaConselho":20,"ligaCampeao":60,"dueloVitoria":15,"dueloEmpate":0,"dueloDerrota":0,"dueloTeto":60}'::jsonb CHECK (jsonb_typeof(pontuacao) = 'object'),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS public.equipes (
  id text PRIMARY KEY CHECK (id IN ('A', 'B', 'C', 'D')),
  ordem integer NOT NULL UNIQUE CHECK (ordem BETWEEN 1 AND 4),
  nome text NOT NULL CHECK (char_length(nome) BETWEEN 1 AND 40),
  cor text NOT NULL CHECK (cor ~ '^(var\(--[a-z0-9-]+\)|#[0-9a-fA-F]{3,8})$'),
  cor_texto text NOT NULL CHECK (cor_texto ~ '^(var\(--[a-z0-9-]+\)|#[0-9a-fA-F]{3,8})$'),
  crest text NOT NULL CHECK (crest IN ('crest-crimson', 'crest-sapphire', 'crest-emerald', 'crest-gold')),
  jogadores jsonb NOT NULL DEFAULT '["A definir","A definir","A definir","A definir"]'::jsonb CHECK (jsonb_typeof(jogadores) = 'array' AND jsonb_array_length(jogadores) = 4),
  pokedex_especies integer NOT NULL DEFAULT 0 CHECK (pokedex_especies BETWEEN 0 AND 1025),
  insignias integer NOT NULL DEFAULT 0 CHECK (insignias BETWEEN 0 AND 8),
  liga_conselho boolean NOT NULL DEFAULT false,
  liga_campeao boolean NOT NULL DEFAULT false,
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT chk_campeao_inclui_conselho CHECK (NOT liga_campeao OR liga_conselho)
);

CREATE TABLE IF NOT EXISTS public.duelos (
  match_key text PRIMARY KEY CHECK (match_key IN ('A-B', 'A-C', 'A-D', 'B-C', 'B-D', 'C-D')),
  equipe_a text NOT NULL REFERENCES public.equipes(id) ON DELETE RESTRICT,
  equipe_b text NOT NULL REFERENCES public.equipes(id) ON DELETE RESTRICT,
  data_hora text NOT NULL DEFAULT '' CHECK (data_hora = '' OR data_hora ~ '^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2})?$'),
  resultado text NOT NULL DEFAULT 'pendente' CHECK (resultado IN ('pendente', 'vitoria_a', 'vitoria_b', 'empate', 'cancelado')),
  nota text NOT NULL DEFAULT '' CHECK (char_length(nota) <= 60),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT chk_duelo_chave_canonica CHECK (equipe_a < equipe_b AND match_key = equipe_a || '-' || equipe_b)
);

CREATE TABLE IF NOT EXISTS public.historico_alteracoes (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tabela text NOT NULL CHECK (tabela IN ('liga_config', 'equipes', 'duelos')),
  registro_id text NOT NULL CHECK (char_length(registro_id) BETWEEN 1 AND 40),
  acao text NOT NULL CHECK (acao IN ('INSERT', 'UPDATE', 'DELETE')),
  dados_anteriores jsonb,
  dados_novos jsonb,
  alterado_por uuid DEFAULT auth.uid(),
  observacao text NOT NULL DEFAULT '' CHECK (char_length(observacao) <= 160),
  criado_em timestamptz NOT NULL DEFAULT now()
);

INSERT INTO public.liga_config (id) VALUES (1) ON CONFLICT (id) DO NOTHING;

INSERT INTO public.equipes (id, ordem, nome, cor, cor_texto, crest, jogadores, pokedex_especies, insignias, liga_conselho, liga_campeao) VALUES
  ('A', 1, 'Esquadrão Carmesim',   'var(--crimson)',  'var(--crimson-hi)',  'crest-crimson',  '["Rafael","Beatriz","Caio","Eduarda"]'::jsonb,  110, 4, false, false),
  ('B', 2, 'Ordem Safira',        'var(--sapphire)', 'var(--sapphire-hi)', 'crest-sapphire', '["Marina","Pedro","Lucas","Helena"]'::jsonb,     90, 6, false, false),
  ('C', 3, 'Vanguarda Esmeralda', 'var(--emerald)',  'var(--emerald-hi)',  'crest-emerald',  '["Gabriel","Sofia","Thiago","Camila"]'::jsonb,  120, 3, true,  false),
  ('D', 4, 'Tropa Dourada',       'var(--gold)',     'var(--gold)',        'crest-gold',     '["Diego","Larissa","Bruno","Nina"]'::jsonb,      80, 2, false, false)
ON CONFLICT (id) DO NOTHING;

INSERT INTO public.duelos (match_key, equipe_a, equipe_b, data_hora, resultado, nota) VALUES
  ('A-B', 'A', 'B', '2027-01-18T20:00', 'vitoria_a', 'Arena Central'),
  ('B-C', 'B', 'C', '2027-01-25T20:00', 'empate',    'Jogo encerrado sem vencedor'),
  ('A-C', 'A', 'C', '',                 'pendente',  ''),
  ('A-D', 'A', 'D', '',                 'pendente',  ''),
  ('B-D', 'B', 'D', '',                 'pendente',  ''),
  ('C-D', 'C', 'D', '',                 'pendente',  '')
ON CONFLICT (match_key) DO NOTHING;

CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS trigger LANGUAGE plpgsql SET search_path = '' AS $$
BEGIN NEW.updated_at := pg_catalog.now(); RETURN NEW; END; $$;

CREATE OR REPLACE FUNCTION public.registrar_historico_alteracao()
RETURNS trigger LANGUAGE plpgsql SECURITY DEFINER SET search_path = '' AS $$
DECLARE v_antes jsonb := NULL; v_depois jsonb := NULL; v_registro_id text;
BEGIN
  IF TG_OP = 'INSERT' THEN v_depois := pg_catalog.to_jsonb(NEW);
  ELSIF TG_OP = 'UPDATE' THEN
    v_antes := pg_catalog.to_jsonb(OLD); v_depois := pg_catalog.to_jsonb(NEW);
    IF (v_antes - 'updated_at') = (v_depois - 'updated_at') THEN RETURN NEW; END IF;
  ELSIF TG_OP = 'DELETE' THEN v_antes := pg_catalog.to_jsonb(OLD);
  END IF;
  v_registro_id := CASE TG_TABLE_NAME WHEN 'duelos' THEN COALESCE(v_depois ->> 'match_key', v_antes ->> 'match_key', '') ELSE COALESCE(v_depois ->> 'id', v_antes ->> 'id', '') END;
  INSERT INTO public.historico_alteracoes (tabela, registro_id, acao, dados_anteriores, dados_novos, alterado_por)
  VALUES (TG_TABLE_NAME, v_registro_id, TG_OP, v_antes, v_depois, auth.uid());
  RETURN COALESCE(NEW, OLD);
END; $$;

REVOKE EXECUTE ON FUNCTION public.set_updated_at() FROM PUBLIC, anon, authenticated;
REVOKE EXECUTE ON FUNCTION public.registrar_historico_alteracao() FROM PUBLIC, anon, authenticated;

DROP TRIGGER IF EXISTS trg_liga_config_updated_at ON public.liga_config;
CREATE TRIGGER trg_liga_config_updated_at BEFORE UPDATE ON public.liga_config FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
DROP TRIGGER IF EXISTS trg_equipes_updated_at ON public.equipes;
CREATE TRIGGER trg_equipes_updated_at BEFORE UPDATE ON public.equipes FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
DROP TRIGGER IF EXISTS trg_duelos_updated_at ON public.duelos;
CREATE TRIGGER trg_duelos_updated_at BEFORE UPDATE ON public.duelos FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

DROP TRIGGER IF EXISTS trg_liga_config_historico ON public.liga_config;
CREATE TRIGGER trg_liga_config_historico AFTER INSERT OR UPDATE OR DELETE ON public.liga_config FOR EACH ROW EXECUTE FUNCTION public.registrar_historico_alteracao();
DROP TRIGGER IF EXISTS trg_equipes_historico ON public.equipes;
CREATE TRIGGER trg_equipes_historico AFTER INSERT OR UPDATE OR DELETE ON public.equipes FOR EACH ROW EXECUTE FUNCTION public.registrar_historico_alteracao();
DROP TRIGGER IF EXISTS trg_duelos_historico ON public.duelos;
CREATE TRIGGER trg_duelos_historico AFTER INSERT OR UPDATE OR DELETE ON public.duelos FOR EACH ROW EXECUTE FUNCTION public.registrar_historico_alteracao();

REVOKE ALL ON public.liga_config, public.equipes, public.duelos, public.historico_alteracoes FROM anon, authenticated;
GRANT SELECT ON public.liga_config, public.equipes, public.duelos TO anon, authenticated;
GRANT INSERT, UPDATE, DELETE ON public.liga_config, public.equipes, public.duelos TO authenticated;
GRANT SELECT, INSERT ON public.historico_alteracoes TO authenticated;
GRANT USAGE, SELECT ON SEQUENCE public.historico_alteracoes_id_seq TO authenticated;

ALTER TABLE public.liga_config ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.equipes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.duelos ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.historico_alteracoes ENABLE ROW LEVEL SECURITY;

DROP POLICY IF EXISTS "liga_config_select_publico" ON public.liga_config;
CREATE POLICY "liga_config_select_publico" ON public.liga_config FOR SELECT TO anon, authenticated USING (true);
DROP POLICY IF EXISTS "liga_config_write_admin" ON public.liga_config;
CREATE POLICY "liga_config_write_admin" ON public.liga_config FOR ALL TO authenticated USING ((SELECT auth.uid()) IS NOT NULL) WITH CHECK ((SELECT auth.uid()) IS NOT NULL);

DROP POLICY IF EXISTS "equipes_select_publico" ON public.equipes;
CREATE POLICY "equipes_select_publico" ON public.equipes FOR SELECT TO anon, authenticated USING (true);
DROP POLICY IF EXISTS "equipes_write_admin" ON public.equipes;
CREATE POLICY "equipes_write_admin" ON public.equipes FOR ALL TO authenticated USING ((SELECT auth.uid()) IS NOT NULL) WITH CHECK ((SELECT auth.uid()) IS NOT NULL);

DROP POLICY IF EXISTS "duelos_select_publico" ON public.duelos;
CREATE POLICY "duelos_select_publico" ON public.duelos FOR SELECT TO anon, authenticated USING (true);
DROP POLICY IF EXISTS "duelos_write_admin" ON public.duelos;
CREATE POLICY "duelos_write_admin" ON public.duelos FOR ALL TO authenticated USING ((SELECT auth.uid()) IS NOT NULL) WITH CHECK ((SELECT auth.uid()) IS NOT NULL);

DROP POLICY IF EXISTS "historico_select_admin" ON public.historico_alteracoes;
CREATE POLICY "historico_select_admin" ON public.historico_alteracoes FOR SELECT TO authenticated USING ((SELECT auth.uid()) IS NOT NULL);
DROP POLICY IF EXISTS "historico_insert_admin" ON public.historico_alteracoes;
CREATE POLICY "historico_insert_admin" ON public.historico_alteracoes FOR INSERT TO authenticated WITH CHECK ((SELECT auth.uid()) IS NOT NULL);

COMMIT;
```

---

## 3. Passo a passo simples para configurar sua conta

1. **Criar conta:** Acesse [supabase.com](https://supabase.com) e entre com seu e-mail ou GitHub.
2. **Criar projeto:** Clique em **New project**, dê o nome `liga-pokemon-nego`, escolha a região **South America (São Paulo)**, plano **Free** e crie.
3. **Rodar o SQL:** No menu esquerdo, clique em **SQL Editor → New query**, cole o SQL da Seção 2 e clique em **Run**.
4. **Desligar cadastro público:** Vá em **Authentication → Sign In / Providers** (ou **Settings**), desligue **Allow new users to sign up** e salve.
5. **Criar seu usuário Admin:** Vá em **Authentication → Users → Add user → Create new user**, coloque seu e-mail, sua senha forte e marque **Auto Confirm User**.
6. **Pegar as 2 chaves públicas:** Vá em **Project Settings → API** (ou **Data API / API Keys**) e copie:
   - **Project URL** (`https://xxxx.supabase.co`)
   - **Chave pública `anon` / `Publishable key`**

> [!WARNING]
> **Nunca** copie nem envie a chave `service_role` / `Secret key`!

---

## 4. Aviso importante sobre o plano gratuito

> [!IMPORTANT]
> No **plano gratuito (Free)**, o Supabase pode **pausar automaticamente o projeto após ~7 dias sem atividade**. Se acontecer, seus dados não somem — basta entrar no painel do Supabase e clicar em **Resume project**.
