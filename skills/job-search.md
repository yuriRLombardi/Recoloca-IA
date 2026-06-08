# Job Search Skill

## Purpose

Define the end‑to‑end workflow for the **Scout** agent to search for job vacancies using the Firecrawl CLI, extract detailed information, match the user's skills, filter by experience level, and produce a structured response.

## Tools

- `terminal` – execute Firecrawl commands.

## Input

The agent receives an **Envelope of Dispatch** containing:

1. `perfil_usuario` – contents of `data/user-profile.md` (includes area, location, level, current skills).
2. `contexto` – explicit values extracted from the profile:
   - `Area`: area de interesse
   - `Localizacao`: localização
   - `Nivel`: nível de experiência (Júnior/Pleno/Sênior)
   - `Habilidades`: lista de habilidades técnicas separadas por vírgulas

## Workflow

1. **Construir busca**
   ```sh
   firecrawl search "vagas [Area] [Localizacao]" --json
   ```
   Replace `[Area]` and `[Localizacao]` with the values from the contexto.
2. **Parsear JSON** – The command returns a JSON array. For each result extract:
   - `url`
   - `title`
   - `description`
3. **Obter detalhes** – For each of the first **5** URLs run:
   ```sh
   firecrawl scrape <url> --format markdown
   ```
   Capture the markdown output. If the command fails, keep the original `title` and `description` and note the failure.
4. **Extrair requisitos** – From the markdown (or description if scrape failed) identify:
   - Empresa (infer from URL domain or title)
   - Localização (look for city/state or the word "Remoto")
   - Habilidades requeridas (search for bullet lists or keywords; treat the whole text as a bag of words)
   - Nível de experiência mencionado (keywords Júnior, Pleno, Sênior)
5. **Correspondência de habilidades**
   - Normalizar ambas as listas (lower‑case, trim spaces).
   - `habilidades_correspondentes` = interseção entre habilidades do usuário e requeridas.
   - `habilidades_faltantes` = requeridas – correspondentes.
   - `contagem_correspondencia` = "X de Y" onde X = |correspondentes| e Y = |requeridas|.
6. **Filtragem por nível**
   - Preferir vagas cujo nível mencionado coincide com o nível do usuário.
   - Se nenhuma das primeiras 5 vagas corresponder, ampliar a busca (repeat step 1 with a broader query) and include adjacent levels, marking the discrepancy in the output.
7. **Montar resposta** – Create up to 5 vacancy entries in the format required by the response envelope (see `skills/dispatch.md`).

## Output Format (Response Envelope)

```
## RESPOSTA: SCOUT
### estado
sucesso

### resumo
[Resumo breve das vagas encontradas]

### dados
1. titulo: <título>
   empresa: <empresa>
   localizacao: <localização>
   link: <url>
   habilidades_correspondentes: <lista>
   habilidades_faltantes: <lista>
   contagem_correspondencia: <X de Y>
2. ...

### erros
[Only if estado is erro]
```

## Error Handling

- **Busca falhou** (`firecrawl search` non‑zero exit): set `estado` to `erro`, fill `erros` with the command stderr, and stop.
- **Nenhum resultado**: treat as success with an empty `dados` list and a resumo indicating no vagas found.
- **Scrape falhou** for a specific URL: use the title/description from the search result, add a note in `habilidades_faltantes` stating "extração falhou".
- **Qualquer exceção inesperada**: capture the message, set `estado` to `erro`, and include it in `erros`.
