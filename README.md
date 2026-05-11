# StudyFlow

App moderno de produtividade para estudantes. Organize matérias, crie planos de estudo, controle tempo com timer Pomodoro, acompanhe progresso e mantenha uma rotina produtiva.

## Tecnologias

- Next.js 14 + React 18 + TypeScript
- Tailwind CSS
- Recharts (gráficos)
- Supabase (auth + database)
- Lucide React (ícones)
- date-fns
- Framer Motion

## Funcionalidades

1. **Dashboard** — resumo do dia, tempo estudado, streak, progresso geral
2. **Matérias** — cadastro com cor, prioridade, meta semanal, progresso
3. **Tópicos** — status, dificuldade, deadline, barra de progresso automática
4. **Timer Pomodoro** — 25/5, 50/10, modo livre, círculo de progresso
5. **Planejamento Semanal** — blocos por dia com matéria, horário, duração
6. **Histórico** — filtros por matéria, data, tipo de sessão
7. **Estatísticas** — gráficos de tempo por dia e por matéria, metas vs real
8. **Metas** — daily/weekly hours, concluir matéria, revisar tópico
9. **Revisões** — sistema de revisão espaçada (1, 3, 7, 15 dias)
10. **Notas** — anotações vinculadas a matérias/tópicos, favoritar
11. **Configurações** — tema claro/escuro, reset de dados, logout

## Instalação

```bash
# 1. Extrair o projeto
tar -xzf studyflow.tar.gz
cd studyflow

# 2. Instalar dependências
npm install

# 3. Configurar Supabase
cp .env.local.example .env.local
# Edite .env.local com suas credenciais do Supabase

# 4. Rodar localmente
npm run dev
```

## Configuração do Supabase

1. Crie um projeto em [supabase.com](https://supabase.com)
2. Vá em SQL Editor e execute o conteúdo de `supabase/schema.sql`
3. Em Authentication > Settings, habilite Email provider
4. Copie URL e anon key para `.env.local`

## Estrutura do Projeto

```
app/
  layout.tsx          # Root layout com providers
  globals.css         # Estilos globais + tema dark
  page.tsx            # Dashboard
  login/page.tsx      # Autenticação
  subjects/page.tsx   # Lista de matérias
  subjects/[id]/      # Detalhes da matéria + tópicos
  timer/page.tsx      # Timer Pomodoro
  planning/page.tsx   # Calendário semanal
  history/page.tsx    # Histórico de sessões
  stats/page.tsx      # Gráficos e estatísticas
  goals/page.tsx      # Metas
  reviews/page.tsx    # Revisões espaçadas
  notes/page.tsx      # Notas rápidas
  settings/page.tsx   # Configurações
components/ui/        # Componentes reutilizáveis
hooks/
  use-auth.tsx        # Contexto de autenticação
  use-data.tsx        # Contexto de dados + localStorage
lib/
  supabase.ts         # Cliente Supabase
  database.types.ts   # Tipagem TypeScript
  utils.ts            # Utilitários
  sample-data.ts      # Dados de exemplo
supabase/
  schema.sql          # Schema completo do banco
```

## Autenticação

O app já inclui:
- Login/cadastro com email e senha
- Persistência local (localStorage) para demonstração
- Estrutura pronta para integrar Supabase Auth

Para ativar Supabase Auth real, substitua as funções em `hooks/use-auth.tsx` pelas chamadas ao Supabase.

## Próximos Passos

- Integrar Supabase Auth completo
- Sincronizar dados com Supabase em vez de localStorage
- Adicionar notificações push para lembretes
- Exportar dados para CSV/PDF
