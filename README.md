# IR Retido em Notas Fiscais

Página estática que consulta um CNPJ, identifica o CNAE da empresa e calcula o IR retido sobre o valor de uma nota fiscal, usando a tabela de alíquotas por CNAE incluída no projeto.

## Como usar

1. Abra `index.html` no navegador (duplo clique).
2. Digite o CNPJ e clique em **Consultar**.
3. Confira o CNAE e a alíquota sugerida, ajuste se necessário e informe o valor da nota.
4. Gere o PDF com o resultado.

Não precisa instalar nada. Empresas do Simples Nacional não têm retenção por tabela de CNAE, e a página informa isso.

## Arquivos

- `index.html`: estrutura da página e carregamento dos scripts.
- `app.js`: validação do CNPJ, consulta às APIs, cálculo da retenção e geração do PDF.
- `cnae-data.js`: tabela de CNAE, descrição, alíquota de IR e natureza do rendimento.

## Dependências

- **Internet** para consultar o CNPJ nas APIs públicas BrasilAPI, Minha Receita e CNPJ.ws. A página tenta uma em seguida da outra se alguma falhar.
- **jsPDF**, carregado pelo CDN cdnjs no `index.html`.
- **Google Fonts**, para a fonte da página.

## Atenção

- A alíquota vem de `cnae-data.js`. Se a tabela mudar, atualize esse arquivo.
- A ferramenta calcula uma estimativa para conferência. Não substitui a análise fiscal do contador.
