Para gerar e analisar uma coleção, acesse o [admin](https://art-decoder.bienal.berinfontes.com/admin/login/?next=/admin/) e faça o login.

## Gerando e analisando uma coleção

Os passo-a-passo é depois de logado é:

- Acesse a página de [listagem de coleções](https://art-decoder.bienal.berinfontes.com/admin/core/collection/); 
- Clicar no botão verde chamado "Adicionar Coleção";
- No formulário, na aba "Coleção" entrar com os dados da coleção e na aba "Imagens" fazer o upload das imagens (máximo de 100 imagens por coleção);
- Depois da coleção criada, volte para a página de listagem e confirme se a nova seleção está aparecendo;
- Em caso afirmativo, marque a seleção clicando no checkbox a esquerda do seu nome e na seleção embaixo da listagem selecione "Rodar AI nas imagens da coleção" e depois clique em ir;

Esse processo iniciará a análise de todas as imagens daquela coleção através dos serviços da AWS, Microsoft, Google e IBM, além da detecção de objetos utilizando o YOLO.

## Estudando os resultados

Os resultados estão disponíveis no frontend do DataViz. Esse frontent tem duas partes que importam:

- A página de [listagem de coleções](https://testingdataviz.github.io/BienalArtDecoder/collections.html) que apresenta o ID sequencial, nome e data de cada uma das coleções;
- A página com o [conteúdo das análises](https://testingdataviz.github.io/BienalArtDecoder/index.html) para a cada imagem da coleção;

Para ver o conteúdo de uma análise, você precisará acessar a página de [conteúdo das análises](https://testingdataviz.github.io/BienalArtDecoder/index.html) e entrar com o ID da coleção no campo `Collection Number` que fica bem no cabeçalho da página. Basta entrar com o número que, depois de um tempinho, serão listadas as imagens. Neste exato momento temos 3 coleções com resultados disponíveis:

- ID 2 - 75 fotos;
- ID 3 - 76 fotos;
- ID 4 - 77 fotos;