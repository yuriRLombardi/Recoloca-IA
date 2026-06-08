# Course Search – Busca de Cursos na Alura

## Visão Geral

Skill que define o fluxo completo que o agente **Curator** deve seguir para buscar cursos na plataforma **alura.com.br** usando o CLI **Firecrawl**. O objetivo é gerar recomendações de cursos que preencham as habilidades faltantes do usuário.

## Entrada

- **perfil_usuario** – conteúdo do arquivo `data/user-profile.md` (texto markdown).
- **contexto** – string contendo:
  - `Habilidades_faltantes: [lista separada por vírgulas]`
  - `Nivel: [Júnior|Pleno|Sênior]`

## Saída

Um *Envelope de Resposta* (ver `skills/dispatch.md`) contendo:
- `estado` – `sucesso` ou `erro`.
- `resumo` – frase curta para o usuário.
- `dados` – lista numerada de cursos com pares chave‑valor:
  ```
  1. titulo: [Título do Curso]
     link: [URL]
     nivel: [Júnior|Pleno|Sênior]
     habilidades_cobertas: [habilidade1, habilidade2]
     carga_horaria: [X horas]
     descricao_resumida: [texto]
  ```
- `erros` – descrição de falhas, se houver.

## Fluxo de Execução

1. **Parse do contexto**
   - Extrair a lista de habilidades faltantes (split por vírgula, remover espaços).
   - Capturar o nível de experiência do usuário.
2. **Iterar sobre habilidades**
   Para cada `habilidade` na lista:
   - Construir a query: `firecrawl search "cursos alura {habilidade}" --json`.
   - Executar a query via `terminal` (working directory pode ser a raiz do projeto).
   - Analisar a saída JSON (campo `results` contendo `url`, `title`, `description`).
   - Limitar a **máximo 5** URLs por habilidade.
3. **Scrape detalhado**
   - Para cada URL obtida, executar `firecrawl scrape <url> --format markdown`.
   - Extrair informações relevantes do markdown:
     - Título (geralmente cabeçalho `#` ou primeira linha).
     - Descrição resumida (primeiro parágrafo).
     - Carga horária (procure por padrão `\d+\s*horas` ou `\d+h`).
     - Nível do curso (palavras-chave `iniciante`, `intermediário`, `avançado` → mapear para Júnior/Pleno/Sênior).
     - Pré‑requisitos ou habilidades listadas (busque por termos `Pré‑requisitos`, `Requisitos`, `Habilidades`).
   - Normalizar o nível do curso para o mesmo vocabulário usado no perfil.
4. **Filtragem**
   - Descartar cursos cujo nível não corresponda ao nível do usuário (ex.: usuário Júnior → aceitar apenas cursos `iniciante`/`Júnior`).
   - Remover cursos que já contenham habilidades que o usuário já domina (comparar com a lista de habilidades atuais do perfil).
5. **Agrupamento e Ordenação**
   - Agrupar cursos por URL única.
   - Para cada curso, determinar `habilidades_cobertas` comparando as habilidades listadas nos pré‑requisitos com a lista de habilidades faltantes.
   - Ordenar a lista final:
     1. Maior número de `habilidades_cobertas`.
     2. Menor `carga_horaria`.
6. **Construção do Envelope de Resposta**
   - Se ao menos um curso foi encontrado, `estado: sucesso`.
   - `resumo`: ex. "Encontrei X cursos que cobrem Y das habilidades faltantes."
   - `dados`: lista numerada conforme especificado.
   - Caso nenhuma habilidade gere resultados, `estado: erro` e `erros` explicando que não foram encontrados cursos.
7. **Persistência**
   - Gravar o envelope completo em `data/course-search-results.md` (usar `write_file`).

## Tratamento de Erros

- **Falha no `firecrawl search`**: capturar a mensagem de erro, definir `estado: erro` e incluir a mensagem em `erros`.
- **Falha no `firecrawl scrape`**: registrar a URL problemática em `erros` mas continuar processando as demais URLs.
- **JSON inválido**: registrar erro e abortar a iteração.
- **Nenhum curso encontrado**: `estado: erro` com mensagem amigável.

## Requisitos de Ferramentas

- **terminal** – para executar os comandos CLI do Firecrawl.
- **write_file** – para salvar o resultado final.
- **read_file** – opcional, caso seja necessário ler `data/user-profile.md` dentro da skill (geralmente o agente já recebe o conteúdo).

## Exemplo de Uso (Pseudo‑código)

```python
# Recebe envelope de despacho
perfil = envelope["perfil_usuario"]
contexto = envelope["contexto"]

# Parse contexto
habilidades = [h.strip() for h in contexto.split('Habilidades_faltantes:')[1].split('\n')[0].split(',')]
nivel = re.search(r'Nivel:\s*(\w+)', contexto).group(1)

cursos = []
for hab in habilidades:
    cmd = f'firecrawl search "cursos alura {hab}" --json'
    result = terminal(cd='recoloca-ia', command=cmd)
    # parse JSON, iterate URLs (max 5)
    for url in urls[:5]:
        scrape = terminal(cd='recoloca-ia', command=f'firecrawl scrape {url} --format markdown')
        # extract fields, filter, add to cursos

# ordenar, montar envelope, write_file(...)
```

## Observações

- O agente **Curator** não deve modificar `data/user-profile.md`; apenas lê.
- Todas as respostas devem ser listas numeradas, sem tabelas markdown, conforme a política MoE.
- O envelope de resposta deve seguir exatamente o modelo definido em `skills/dispatch.md`.
