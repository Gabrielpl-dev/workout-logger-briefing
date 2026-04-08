# UX e Design

## Princípio central

> O app é usado dentro da academia, com pressa, entre uma série e outra, com uma mão suja de magnésio.

Cada decisão de design deve passar por esse filtro.

---

## Mobile-first

- Layout exclusivo para portrait (vertical)
- Largura máxima: 430px (iPhone Pro Max)
- Sem versão desktop obrigatória — pode ser responsivo, mas o foco é mobile

---

## Tema

- **Dark mode obrigatório** — academia tem pouca luz, tela branca incomoda
- Background: `#0a0a0a` ou similar (preto profundo, não cinza)
- Texto primário: `#f0f0f0`
- Texto secundário: `#888`
- Acento: uma cor vibrante única — sugestão: `#c8f542` (verde-limão) ou `#ff6b35` (laranja). Escolha uma e use consistentemente
- Verde para progresso positivo: `#4caf50`
- Vermelho para progresso negativo: `#f44336`

---

## Tipografia

- Sem Inter, Roboto ou Arial
- Display/headings: fonte com personalidade — sugestão: `Barlow Condensed`, `DM Mono`, ou `Syne`
- Body/inputs: legível e neutro — sugestão: `IBM Plex Sans` ou `Figtree`
- Carregar via Google Fonts

---

## Tamanhos de toque

- Altura mínima de qualquer elemento tocável: **48px**
- Campos de input (reps/carga): **56px de altura mínima**
- Fonte dos inputs: **20px mínimo** — fácil de ler em movimento
- Botão salvar: **full width**, **56px de altura**

---

## Inputs numéricos

- `inputMode="numeric"` em todos os campos de reps e carga
- `type="number"` com `min="0"`
- Sem spinner nativo (ocultar com CSS: `input[type=number]::-webkit-inner-spin-button { display: none }`)
- Placeholder: `"reps"` e `"kg"`
- Seleciona todo o conteúdo ao focar (`onFocus`: `e.target.select()`)

---

## Animações e feedback

- **Salvar exercício**: checkmark animado rápido (300ms) antes de limpar o formulário
- **Erro de validação**: shake horizontal nos campos inválidos (CSS keyframe, sem library)
- **Card de exercício salvo**: slide-in suave vindo de baixo
- **Card "Última vez"**: fade-in ao aparecer
- Sem animações de página — transição entre abas instantânea

---

## Navegação (bottom tabs)

```
[ 💪 Treino ]     [ 📋 Histórico ]
```

- Tabs fixas no rodapé
- Ativa: ícone + label com acento colorido
- Inativa: ícone + label em cinza
- Sem shadow exagerado — borda sutil no topo

---

## Estados de loading

- Não há loading states — tudo é localStorage (síncrono)
- Se futuramente houver operação assíncrona, usar skeleton simples

---

## Acessibilidade mínima

- Labels nos inputs (`aria-label` se não tiver label visível)
- Contraste mínimo 4.5:1 para texto
- Focus ring visível nos campos
