# Feature: Aba Treino

## Visão geral

Tela principal do app. É onde o usuário passa 95% do tempo.

---

## Fluxo passo a passo

### 1. Entrada no app

- Tela exibe um campo de texto grande no topo: placeholder `"Exercício..."`
- Se houver treino do dia em andamento salvo, exibe os exercícios já registrados abaixo (somente leitura, colapsados)
- Foco automático no campo de nome ao abrir

### 2. Nome do exercício

- Usuário digita o nome livremente (ex: "Supino Inclinado", "Rosca Direta")
- Nenhuma sugestão ou autocomplete — campo livre
- Confirma com Enter ou botão `→`

### 3. Séries

Após confirmar o nome, aparecem automaticamente **3 linhas de série**:

```
Série 1   [ reps ]   [ kg ]
Série 2   [ reps ]   [ kg ]
Série 3   [ reps ]   [ kg ]
           [ + Série ]
```

- Campos numéricos com `inputMode="numeric"` (abre teclado numérico no celular)
- Campos vazios por padrão — sem sugestão de valores anteriores nesta tela
- Tab/Enter navega entre campos automaticamente
- Botão `+ Série` adiciona mais uma linha no final
- Linha pode ser removida com swipe ou botão `×` (apenas se tiver mais de 3 linhas)

### 4. Salvar exercício

Botão `Salvar` (fixo no rodapé da seção de séries):

- Valida que ao menos 1 série tem reps e carga preenchidos
- Se inválido: shake visual no campo vazio, sem alert nativo
- Se válido:
  - Salva o exercício no objeto do treino atual no localStorage
  - Animação de confirmação (checkmark rápido)
  - Limpa o formulário completamente
  - Volta o foco para o campo de nome
  - Exercício salvo aparece na lista abaixo como card colapsado

### 5. Lista de exercícios do treino atual

Abaixo do formulário de input, lista os exercícios já salvos na sessão:

```
✓ Supino Reto         3 séries
✓ Crucifixo           3 séries
✓ Tríceps Pulley      4 séries
```

- Toque no card expande e mostra as séries
- Toque novamente colapsa
- Não é editável (para editar, feature futura)

---

## Salvamento automático

- O treino em andamento é salvo no localStorage **a cada alteração de campo**
- Não há botão "Finalizar treino"
- Ao fechar/reabrir o app no mesmo dia: retoma o treino automaticamente sem perguntar
- Ao abrir num dia diferente com treino anterior incompleto: exibe banner `"Treino de [data] não finalizado — ver?"` com opção de ignorar ou visualizar no histórico

---

## Comparação inline (opcional ao logar)

Quando o usuário confirma o nome de um exercício que já foi feito antes:

- Aparece um pequeno card colapsável acima das séries: `"Última vez: 05/04"` 
- Ao expandir, mostra as séries da última sessão desse exercício
- Serve como referência para bater ou superar
- Não preenche os campos automaticamente — só mostra

```
▼ Última vez — 05/04
  Série 1: 10 reps × 60kg
  Série 2: 8 reps × 60kg
  Série 3: 6 reps × 60kg
```
