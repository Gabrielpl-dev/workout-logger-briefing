# Estrutura de Dados

## localStorage — Chaves utilizadas

| Chave | Tipo | Descrição |
|---|---|---|
| `wl_index` | `string[]` | Array de datas com treinos salvos |
| `wl_treino_YYYY-MM-DD` | `Treino` | Objeto do treino de cada dia |
| `wl_rascunho` | `Treino` | Treino em andamento (sobrescrito a cada alteração) |

---

## Schema: Treino

```typescript
interface Treino {
  data: string;           // "2026-04-07"
  inicio: string;         // ISO 8601: "2026-04-07T18:30:00"
  fim: string | null;     // null se não encerrado explicitamente
  exercicios: Exercicio[];
}
```

---

## Schema: Exercicio

```typescript
interface Exercicio {
  id: string;             // uuid v4 gerado no momento do save
  nome: string;           // "Supino Reto" — sempre Title Case, trim aplicado
  timestamp: string;      // ISO 8601 do momento que foi salvo
  series: Serie[];
}
```

---

## Schema: Serie

```typescript
interface Serie {
  reps: number;           // inteiro positivo, mínimo 1
  carga: number;          // float, mínimo 0 (0 = peso corporal)
}
```

---

## Exemplo completo

```json
// Chave: "wl_treino_2026-04-07"
{
  "data": "2026-04-07",
  "inicio": "2026-04-07T18:30:00",
  "fim": null,
  "exercicios": [
    {
      "id": "a1b2c3d4-...",
      "nome": "Supino Reto",
      "timestamp": "2026-04-07T18:35:22",
      "series": [
        { "reps": 10, "carga": 60 },
        { "reps": 8,  "carga": 60 },
        { "reps": 6,  "carga": 60 }
      ]
    },
    {
      "id": "e5f6g7h8-...",
      "nome": "Crucifixo",
      "timestamp": "2026-04-07T18:42:10",
      "series": [
        { "reps": 12, "carga": 14 },
        { "reps": 10, "carga": 14 },
        { "reps": 8,  "carga": 12 }
      ]
    }
  ]
}

// Chave: "wl_index"
["2026-04-07", "2026-04-05", "2026-04-02", "2026-03-30"]
```

---

## Funções utilitárias esperadas

```typescript
// Busca todas as ocorrências de um exercício pelo nome (case-insensitive)
function getHistoricoExercicio(nome: string): { data: string; series: Serie[] }[]

// Retorna o treino do dia atual ou cria um novo
function getTreinoHoje(): Treino

// Salva exercício no treino do dia e persiste no localStorage
function salvarExercicio(exercicio: Omit<Exercicio, 'id' | 'timestamp'>): void

// Normaliza nome: trim + Title Case
function normalizarNome(nome: string): string

// Retorna a última sessão de um exercício (exceto o treino atual)
function getUltimaSessionExercicio(nome: string): { data: string; series: Serie[] } | null
```
