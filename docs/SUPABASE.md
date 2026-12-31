# Banco de Dados (Supabase) — Modo Livre (Players Individuais)

## SQL para rodar no SQL Editor do Supabase

```sql
BEGIN;

-- Tabela de jogadores individuais (substitui as equipes fixas)
CREATE TABLE IF NOT EXISTS public.players (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nome text NOT NULL CHECK (char_length(nome) BETWEEN 1 AND 40),
  pontos integer NOT NULL DEFAULT 0,
  vitorias integer NOT NULL DEFAULT 0,
  updated_at timestamptz NOT NULL DEFAULT now()
);

ALTER TABLE public.players ENABLE ROW LEVEL SECURITY;

DROP POLICY IF EXISTS "players_select_publico" ON public.players;
CREATE POLICY "players_select_publico"
  ON public.players FOR SELECT TO anon, authenticated USING (true);

DROP POLICY IF EXISTS "players_write_admin" ON public.players;
CREATE POLICY "players_write_admin"
  ON public.players FOR ALL TO authenticated
  USING ((SELECT auth.uid()) IS NOT NULL)
  WITH CHECK ((SELECT auth.uid()) IS NOT NULL);

GRANT SELECT ON public.players TO anon, authenticated;
GRANT INSERT, UPDATE, DELETE ON public.players TO authenticated;
GRANT USAGE, SELECT ON SEQUENCE public.players_id_seq TO authenticated;

COMMIT;
```
