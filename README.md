# Metas 2026 por Cargo

Metas, pesos e atingimento dos cargos da Superintendência Interior. Abre em `index.html`, sem instalação.

Antes ficava em `teste/metas.html`, junto com o painel de Produtividade de Esgoto.

A cada alteração, aumente `VERSAO` e o histórico de versões em `index.html`.
Não envie planilhas nem evidências para este repositório.

## Pasta conectada na Central de links

O painel não tem botão de conectar pasta. A pasta é conectada uma vez, na [Central de links](https://comercialadrclaude-adr.github.io/Central-Comercial/), e vale para todos os painéis do mesmo endereço (Chrome ou Edge).

- **Onde fica:** IndexedDB `aguas_central_pasta` (versão 1), loja `pasta`, chave `raiz`. Não mude esses nomes. A pasta que o painel guardava antes só é usada quando a Central não tem nenhuma.
- **Qual pasta é lida:** a subpasta com "Metas" e "2026" no nome. A busca olha só o nome das pastas, até 3 níveis abaixo da conectada, e ignora as que começam com ponto. Sem achar, lê a pasta toda.
- **Permissão:** com "Permitir em todas as visitas" a pasta abre sozinha. Sem isso, aparece o botão "Carregar a pasta", e o primeiro clique em qualquer lugar também carrega.
- **Data embaixo do nome:** a data de modificação do arquivo mais recente entre os carregados.
- **Gravação:** resultados, evidências, subpastas e modelos só são criados dentro dessa subpasta, depois de clicar em "Permitir gravação". Se ela não for achada, nada é criado.
- **Código:** `pasta-do-painel.js`, igual em todos os repositórios de painéis. Ao mudar, copie para os outros.
