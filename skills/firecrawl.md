# Firecrawl Skill

## Descrição

Skill que define como usar o CLI `firecrawl` para buscar e extrair conteúdo da web. É utilizada pelos agentes que precisam acessar dados externos, como o Scout.

## Ferramentas

- `terminal` – executar comandos de linha de comando.

## Comandos Principais

1. **Buscar vagas**
   ```sh
   firecrawl search "vagas [AREA] [LOCALIZACAO]" --json
   ```
   - Retorna um JSON contendo uma lista de resultados com campos típicos: `url`, `title`, `description`.

2. **Extrair detalhes da vaga**
   ```sh
   firecrawl scrape <URL> --format markdown
   ```
   - Retorna o conteúdo da página em Markdown, facilitando a extração de requisitos e informações da empresa.

## Tratamento de Erros

- Se o comando `firecrawl` retornar código de saída diferente de 0, capturar a saída de erro e relatar no campo `erros` do envelope de resposta.
- Caso a busca não retorne resultados, o agente deve informar ao usuário e sugerir ampliar os termos de busca.
- Se a extração (`scrape`) falhar para uma URL específica, usar o título e a descrição disponíveis no resultado da busca e anotar que a extração falhou.
