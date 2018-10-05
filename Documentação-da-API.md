## Bienal Art Decoder

Para estudarmos os dados resultantes das diversas análises, reutilizamos uma interface em frontend que está disponível em [testingdataviz.github.io/BienalArtDecoder/index.html](https://testingdataviz.github.io/BienalArtDecoder/index.html). Essa interface consome os de uma API pública que será documentada no restante dessa página. A API expõe seus dados como [Creative Commons Attribution-ShareAlike 
4.0 International Public License](https://creativecommons.org/licenses/by-sa/4.0/legalcode). A API se encontra disponível em `https://art-decoder.bienal.berinfontes.com`.

A API possui 2 endpoints únicos que só respondem a requisições HTTP por método `GET`. São eles:

- `/api/collection/`
- `/api/collection/<collection_id>/`

## Listando as coleções 

Você pode ver um exemplo de como os dados são retornados por essa requisição [neste link](https://art-decoder.bienal.berinfontes.com/api/collection/). A resposta válida será sempre uma **lista** com dados de uma coleção como o exemplo que segue:

```
[
    {
        "id": 2,
        "detail_url": "/api/collection/2/",
        "processed": true,
        "title": "passado_presente_001",
        "date": "2018-08-04"
    },
    {
        "id": 3,
        "detail_url": "/api/collection/3/",
        "processed": true,
        "title": "passado_presente_002",
        "date": "2018-08-04"
    },
]
```