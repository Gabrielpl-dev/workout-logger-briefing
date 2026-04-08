# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é este repositório

Este é o briefing completo do **Workout Logger** — um app React minimalista de log de treino. O repositório contém apenas especificações (sem código). Leia os docs abaixo antes de implementar qualquer coisa.

**Ordem de leitura obrigatória:**
1. `overview/produto.md` — problema, proposta de valor, usuário-alvo
2. `features/aba-treino.md` + `features/aba-historico.md` — fluxos principais
3. `data/estrutura.md` — schema exato do localStorage (não inventar)
4. `design/fora-do-escopo.md` — o que NÃO construir
5. `technical/stack.md` — stack, estrutura de arquivos, convenções

---

## Stack

- **React 18 + Vite** (JS puro, sem TypeScript na v1)
- **CSS Modules ou Tailwind** (sem UI library)
- **Estado:** `useState` + `useReducer` (sem Redux/Zustand)
- **Persistência:** `localStorage` nativo com prefixo `wl_`
- **Roteamento:** estado interno (sem React Router — só 2 abas)
- **Ícones opcionais:** `lucide-react`
- **UUIDs:** `crypto.randomUUID()` nativo

### Setup

```bash
npm create vite@latest workout-logger -- --template react
cd workout-logger
npm install
npm run dev
```

---

## Arquitetura

O app tem **2 abas** gerenciadas por estado interno (`App.jsx`):

### Aba Treino (tela principal, 95% do uso)
- Campo de nome livre → confirma → aparecem 3 linhas de série (reps + kg) → salvar
- Ao confirmar nome com histórico: exibe card colapsável "Última vez" como referência (não preenche campos)
- Exercícios salvos aparecem abaixo como cards colapsados
- Auto-save no localStorage a cada alteração

### Aba Histórico
- Lista de treinos por data (mais recente primeiro)
- Toque no card → expande exercícios com séries
- Toque em exercício → tela de comparação entre as 2 sessões mais recentes (com indicadores ↑↓=) + linha do tempo completa

### Hooks principais
- **`useTreino`** — estado do treino atual, `adicionarExercicio()`, auto-save
- **`useHistorico`** — `getTreinos()`, `getTreino(data)`, `getHistoricoExercicio(nome)`, `getUltimaSessionExercicio(nome)`

### Utils
- **`storage.js`** — abstração do localStorage com prefixo `wl_`
- **`exercicio.js`** — `normalizarNome()` (trim + Title Case), `getHistoricoExercicio()`, `getUltimaSessionExercicio()`
- **`data.js`** — formatação de datas em pt-BR

---

## Schema do localStorage

| Chave | Tipo |
|---|---|
| `wl_index` | `string[]` — datas com treinos salvos |
| `wl_treino_YYYY-MM-DD` | objeto `Treino` |
| `wl_rascunho` | treino em andamento (sobrescrito a cada alteração) |

```json
{
  "data": "2026-04-07",
  "inicio": "2026-04-07T18:30:00",
  "fim": null,
  "exercicios": [
    {
      "id": "uuid-v4",
      "nome": "Supino Reto",
      "timestamp": "2026-04-07T18:35:22",
      "series": [
        { "reps": 10, "carga": 60 }
      ]
    }
  ]
}
```

---

## Convenções obrigatórias

- Datas internas sempre em `YYYY-MM-DD`; exibição sempre em pt-BR (`"Terça, 07 Abr 2026"`)
- Nomes de exercícios sempre em Title Case após salvar; comparação histórica é case-insensitive
- IDs gerados com `crypto.randomUUID()`
- `carga: 0` é válido (peso corporal); `reps: 0` não é permitido
- 1 treino por dia — exercícios adicionados no mesmo dia são acumulados no mesmo registro
- Zero dependências de rede — funciona 100% offline

## Design obrigatório

- **Dark mode**: fundo `#0a0a0a`, texto `#f0f0f0`, acento `#c8f542` (ou `#ff6b35`) — escolher um e manter consistente
- **Mobile-first portrait**, largura máxima 430px
- Inputs numéricos: `inputMode="numeric"`, altura mínima 56px, fonte mínima 20px, sem spinner nativo
- Elementos tocáveis: altura mínima 48px
- Fontes com personalidade (ex: Barlow Condensed, DM Mono, Syne) — não usar Inter/Roboto/Arial
- Animações: checkmark ao salvar (300ms), shake nos campos inválidos, slide-in dos cards salvos

## Fora do escopo (v1)

Não implementar: autocomplete de exercícios, templates, biblioteca de exercícios, gráficos, timer, backend, sync, conta de usuário, notificações push, export de dados.
