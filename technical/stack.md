# Stack e Estrutura Técnica

## Stack

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Framework | React 18 + Vite | Rápido, sem overhead |
| Estilo | CSS Modules ou Tailwind | Sem UI lib pesada |
| Estado | useState + useReducer | Sem Redux, sem Zustand |
| Persistência | localStorage (nativo) | Sem backend, offline-first |
| Roteamento | Estado interno (sem React Router) | Só 2 abas, sem necessidade de router |
| Tipagem | JavaScript puro | Sem TypeScript na v1 para agilidade |

---

## Setup inicial

```bash
npm create vite@latest workout-logger -- --template react
cd workout-logger
npm install
npm run dev
```

Sem dependências extras obrigatórias. Se quiser ícones: `lucide-react`. Se quiser UUID: `crypto.randomUUID()` nativo do browser.

---

## Estrutura de arquivos sugerida

```
src/
├── App.jsx                    # Root: tabs + estado global da aba ativa
├── main.jsx
│
├── components/
│   ├── TabBar.jsx             # Bottom navigation com 2 abas
│   │
│   ├── treino/
│   │   ├── AbaTreino.jsx      # Container da aba treino
│   │   ├── ExercicioForm.jsx  # Campo de nome + linhas de série + botão salvar
│   │   ├── SerieRow.jsx       # Uma linha de série (reps + carga + remover)
│   │   ├── UltimaVez.jsx      # Card colapsável com histórico do exercício
│   │   └── ExercicioSalvo.jsx # Card colapsável dos exercícios do treino atual
│   │
│   └── historico/
│       ├── AbaHistorico.jsx   # Container da aba histórico
│       ├── TreinoCard.jsx     # Card de um treino na lista
│       ├── ExercicioItem.jsx  # Item de exercício dentro do treino card
│       └── Comparacao.jsx     # Tela de comparação lado a lado
│
├── hooks/
│   ├── useTreino.js           # Estado e operações do treino atual
│   └── useHistorico.js        # Leitura e busca no histórico
│
├── utils/
│   ├── storage.js             # Abstração do localStorage (get, set, list)
│   ├── exercicio.js           # normalizarNome, getHistorico, getUltimaSession
│   └── data.js                # Formatação de datas em pt-BR
│
└── styles/
    ├── global.css             # Reset, variáveis CSS, dark theme base
    └── components/            # CSS modules por componente (se usar CSS Modules)
```

---

## Variáveis CSS globais (global.css)

```css
:root {
  --bg: #0a0a0a;
  --bg-card: #161616;
  --bg-input: #1e1e1e;
  --text-primary: #f0f0f0;
  --text-secondary: #888;
  --accent: #c8f542;         /* ou a cor escolhida */
  --green: #4caf50;
  --red: #f44336;
  --border: #2a2a2a;
  --radius: 12px;
  --radius-sm: 8px;
}
```

---

## Lógica de storage (utils/storage.js)

```javascript
const PREFIX = 'wl_'

export const storage = {
  get: (key) => {
    try {
      const val = localStorage.getItem(PREFIX + key)
      return val ? JSON.parse(val) : null
    } catch { return null }
  },
  set: (key, value) => {
    try {
      localStorage.setItem(PREFIX + key, JSON.stringify(value))
      return true
    } catch { return false }
  },
  remove: (key) => localStorage.removeItem(PREFIX + key),
}
```

---

## Hook: useTreino

Responsabilidades:
- Carregar ou criar treino do dia ao montar
- `adicionarExercicio(nome, series)` — normaliza, valida, salva, atualiza index
- `getExerciciosHoje()` — retorna exercícios da sessão atual
- Auto-save: salva rascunho a cada mudança de estado

## Hook: useHistorico

Responsabilidades:
- `getTreinos()` — lista todos os treinos do index, mais recente primeiro
- `getTreino(data)` — retorna treino de uma data específica
- `getHistoricoExercicio(nome)` — todas as sessões de um exercício, ordenadas
- `getUltimaSessionExercicio(nome)` — sessão mais recente (exceto hoje)

---

## Convenções

- Datas sempre em formato `YYYY-MM-DD` internamente
- Exibição de datas sempre em pt-BR: `"Terça, 07 Abr 2026"`
- Nomes de exercícios sempre em Title Case após salvar
- IDs gerados com `crypto.randomUUID()`
- Nenhum `console.log` no código final
- Nenhuma dependência de rede — o app deve funcionar 100% offline
