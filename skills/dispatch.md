## Protocolo de Despacho e Handoff de Agentes

### Tabela de Roteamento
| Código | Agente   |
|--------|----------|
| A      | Scout    |
| B      | Curator  |
| C      | Coach    |
| D      | Maestro (gerencia o quiz) |

### Formato de Envelope de Despacho (Maestro cria este prompt para `spawn_agent`)
```
## DESPACHO: [NOME_DO_AGENTE]
### referencia_persona
[Conteúdo completo de personas/<nome_do_agente_minusculo>.md]

### tarefa
[Uma frase descrevendo o que o agente deve fazer]

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
[Contexto específico: ex: qual vaga para entrevistar, quais habilidades buscar cursos]

### saida_esperada
[Exatamente em que formato o agente deve retornar]
```

### Formato de Envelope de Resposta (agente despachado retorna isto)
```
## RESPOSTA: [NOME_DO_AGENTE]
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário]

### dados
[Resultados como listas numeradas com pares chave-valor. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado]
```

### Especificações de Handoff por Agente
- **Scout**: Recebe tarefa de busca de vagas, devolve lista de vagas.
- **Curator**: Recebe tarefa de busca de cursos, devolve lista de cursos.
- **Coach**: Recebe tarefa de entrevista simulada, pode ser despachado sequencialmente até 6 vezes para cobrir diferentes fases da entrevista.
- **Maestro**: Gerencia o quiz, gera perfil e apresenta menu.

### Despacho Sequencial do Coach (6 despachos)
1. Coletar informações iniciais da entrevista (cargo, nível, formato).
2. Gerar perguntas de entrevista.
3. Avaliar respostas do usuário.
4. Fornecer feedback.
5. Sugerir melhorias.
6. Resumir a sessão.

### Regras de Tratamento de Erros
- Se um agente retornar `estado: erro`, Maestro deve incluir a mensagem em `erros` ao usuário e oferecer opção de tentar novamente ou abortar.
- Se `spawn_agent` falhar, registrar o erro em `erros` e prosseguir conforme lógica de fallback definida.
