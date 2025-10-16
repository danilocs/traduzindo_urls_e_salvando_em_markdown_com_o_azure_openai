# traduzindo_urls_e_salvando_em_markdown_com_o_azure_openai

Projeto para traduzir URLs e salvar o conteúdo em arquivos Markdown usando Azure OpenAI.

## Descrição

Este repositório contém scripts e exemplos para:
- Acessar URLs fornecidas;
- Extrair o conteúdo relevante da página;
- Usar o serviço Azure OpenAI para traduzir o conteúdo (se necessário);
- Salvar o resultado em arquivos Markdown (.md) organizados por URL.

## Estrutura sugerida
- scripts/ — scripts para baixar e processar URLs
- data/ — arquivos de saída em Markdown
- README.md — este arquivo
- LICENSE — licença do projeto

## Requisitos
- Python 3.10+ (ou outra linguagem conforme preferência)
- Dependências listadas em `requirements.txt` (se for Python)
- Conta e chave do Azure OpenAI (se for usar o serviço)

## Como usar (exemplo)
1. Configure as credenciais do Azure OpenAI (variáveis de ambiente ou arquivo de configuração).
2. Coloque as URLs a processar em um arquivo `urls.txt`.
3. Execute:
```bash
python scripts/process_urls.py --input urls.txt --outdir data/
```
4. Os arquivos .md gerados ficarão em `data/`.

## Licença
Escolha uma licença, por exemplo MIT. Coloque o arquivo `LICENSE` na raiz.
