# Feature: Aba Histórico

## Visão geral

Segunda aba do app. Lista todos os treinos salvos e permite comparar sessões de um mesmo exercício.

---

## Tela principal — Lista de treinos

Treinos listados por data, mais recente no topo:

```
Terça, 07 Abr 2026          Push
  Supino Reto · Crucifixo · Tríceps Pulley · ...

Sábado, 05 Abr 2026         Push
  Supino Reto · Crucifixo · Desenvolvimento · ...

Quarta, 02 Abr 2026         Pull
  Remada Curvada · Puxada · Rosca Direta · ...
```

- Cada card exibe: data, lista resumida de exercícios (truncada se muitos)
- Toque no card → expande e mostra todos os exercícios com suas séries

---

## Tela de detalhe do treino

Ao expandir um treino:

```
Terça, 07 Abr 2026

Supino Reto
  Série 1   10 reps   60 kg
  Série 2    8 reps   60 kg
  Série 3    6 reps   60 kg

Crucifixo
  Série 1   12 reps   14 kg
  Série 2   10 reps   14 kg
  Série 3    8 reps   12 kg
```

- Toque em qualquer exercício → abre tela de comparação desse exercício

---

## Tela de comparação de exercício

Exibe as **2 sessões mais recentes** do exercício selecionado, lado a lado:

```
SUPINO RETO

07/04/2026              05/04/2026
S1  10 reps  60kg  →   10 reps  57.5kg  ↑
S2   8 reps  60kg  →    8 reps  57.5kg  ↑
S3   6 reps  60kg  →    6 reps  55.0kg  ↑
```

### Indicadores visuais por série

| Situação | Indicador |
|---|---|
| Carga maior que sessão anterior | `↑` verde |
| Carga menor que sessão anterior | `↓` vermelho |
| Carga igual | `=` cinza |
| Reps maior com mesma carga | `↑` verde também |
| Sessão anterior não existe | mostra só a atual, sem comparação |

### Histórico completo do exercício

Abaixo da comparação das 2 últimas sessões, exibe linha do tempo de todas as ocorrências:

```
Histórico — Supino Reto

07/04  60kg × 10, 60kg × 8, 60kg × 6
05/04  57.5kg × 10, 57.5kg × 8, 55kg × 6
01/04  55kg × 10, 55kg × 8, 52.5kg × 6
25/03  52.5kg × 10, 52.5kg × 8, 50kg × 6
```

- Mostra carga máxima de cada sessão para leitura rápida

---

## Estados vazios

- Sem nenhum treino salvo: `"Nenhum treino ainda. Vai lá!"` com seta apontando pra aba Treino
- Exercício com só 1 ocorrência: exibe os dados sem comparação, com mensagem `"Primeira vez com esse exercício"`
