# Comportamentos e Edge Cases

## Salvamento e sessão

### Mesmo dia, app fechado e reaberto
- Retoma o treino em andamento automaticamente
- Continua a lista de exercícios do dia, campo de nome vazio pronto para o próximo

### Dia diferente com treino incompleto
- Ao abrir num novo dia, exibe banner não-intrusivo:
  `"Treino de seg, 06 Abr não encerrado — ver no histórico?"`  
- Botões: `Ver` (vai para histórico) | `Ignorar`
- O treino incompleto fica salvo no histórico como está

### Dois treinos no mesmo dia
- Não permitido por padrão — o app opera com 1 treino por dia
- Se o usuário treinar de manhã e à noite: os exercícios da sessão da tarde são adicionados ao mesmo registro do dia

---

## Validação de input

### Campo de nome vazio
- Não abre as linhas de série se o nome estiver vazio
- Campo fica com borda vermelha brevemente se o usuário tentar confirmar vazio

### Séries sem reps ou sem carga
- Ao salvar: destaca os campos não preenchidos com shake
- Não bloqueia se a série estiver completamente vazia (pode ser ignorada)
- Bloqueia se a série tiver só reps OU só carga — os dois são obrigatórios juntos

### Carga zero
- Permitido (ex: exercícios com peso corporal podem ter carga 0)
- Reps zero não permitido — série com 0 reps é ignorada no salvamento

### Nome de exercício duplicado no mesmo treino
- Permitido — o usuário pode fazer o mesmo exercício duas vezes no treino
- São salvos como entradas separadas com timestamp diferente

---

## Dados

### Limite de armazenamento
- localStorage tem limite de ~5MB por domínio
- Estimativa: ~1KB por treino com 5 exercícios × 3 séries
- ~5000 treinos cabem sem problema (mais de 13 anos de treino diário)
- Não implementar aviso de limite por ora

### Nomes de exercícios
- Case-insensitive para comparação histórica: "Supino" e "supino" são o mesmo exercício
- Normalizar para Title Case ao salvar: `"supino reto"` → `"Supino Reto"`
- Trim de espaços nas bordas ao salvar

### Exercício não encontrado no histórico
- Se o usuário digitar um exercício novo (sem histórico), o card "Última vez" não aparece
- Sem mensagem — simplesmente não exibe o card

---

## Navegação

### Botão voltar do celular (Android)
- Na tela de comparação de exercício: volta para o histórico
- Na tela de histórico expandido: colapsa o card
- Na aba principal: não faz nada (sem tela anterior)

### Rotação de tela
- Suporte apenas a portrait (vertical)
- Landscape pode ser ignorado por ora
