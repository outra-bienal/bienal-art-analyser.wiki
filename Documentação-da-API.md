## Bienal Art Decoder

Para estudarmos os dados resultantes das diversas análises, reutilizamos uma interface em frontend que está disponível em [testingdataviz.github.io/BienalArtDecoder/index.html](https://testingdataviz.github.io/BienalArtDecoder/index.html). Essa interface consome os de uma API pública que será documentada no restante dessa página. A API expõe seus dados como [Creative Commons Attribution-ShareAlike 
4.0 International Public License](https://creativecommons.org/licenses/by-sa/4.0/legalcode). A API se encontra disponível em `https://art-decoder.bienal.berinfontes.com`.

A API possui 3 endpoints únicos que só respondem a requisições HTTP por método `GET`. São eles:

- `/api/collection/`
- `/api/collection/<collection_id>/`
- `/api/collection/<collection_id>/image/<image_id>/`

## Coleções e imagens

Existem duas entidades importantes nessa API: **Coleção** e **Imagem**. A coleção não é nada mais que um conjunto de imagens que foram analisadas. A imagem, por sua vez, guarda tanto os dados retornados pela API quanto as imagens que foram geradas por outras análises como o YOLO e o Facebook Detectron. Mais sobre o processo de gerar as análises pode ser encontrado [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Analisando-uma-cole%C3%A7%C3%A3o-de-imagens).

## Listando as coleções 

Para listar as coleções, basta fazer uma requisição como a seguinte:

```
$ curl https://art-decoder.bienal.berinfontes.com/api/collection/?format=json
```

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

## Acessando uma coleção

Para recuperar o resultado das análises para as imagens de uma coleção, basta fazer uma requisição como a seguinte:

```
$ curl https://art-decoder.bienal.berinfontes.com/api/collection/2/?format=json
```

Você pode ver um exemplo de como os dados são retornados por essa requisição [neste link](https://art-decoder.bienal.berinfontes.com/api/collection/11/). A resposta válida sempre apresentará alguns dados da coleção e uma lista na chave `images` com os dados do processamento.

## Acessando uma única imagem

Para recuperar o resultado de uma única imagem, basta fazer uma requisição como a seguinte:

```
$ curl https://art-decoder.bienal.berinfontes.com/api/collection/2/image/10/?format=json
```

Você pode ver um exemplo de como os dados são retornados por essa requisição [neste link](https://art-decoder.bienal.berinfontes.com/api/collection/11/image/741/). A resposta válida sempre apresentará alguns dados da coleção e uma lista na chave `images` com os dados do processamento.

### Entendendo os resultados de uma imagem

Dentro da lista de `images`, para cada elemento temos o seguinte:

```
{
    "processed": true,
    "image": "https://bienal-image-analyser.s3.amazonaws.com/base/presenteamador1.jpeg",
    "yolo_image": "https://bienal-image-analyser.s3.amazonaws.com/yolo/presenteamador1.png",
    "dense_cap_image": "https://bienal-image-analyser.s3.amazonaws.com/dense_cap/presenteamador1-741.png",
    "dense_cap_full_image": "https://bienal-image-analyser.s3.amazonaws.com/dense_cap/full_presenteamador1-741.png",
    "detectron_image": "https://bienal-image-analyser.s3.amazonaws.com/detectron/presenteamador1.png",
    "amazonRekog": {},
    "ibmwatson": {},
    "googlecloud": {},
    "microsoftazure": {},
    "deepAi": {},
    "clarifai": {},
}
```

**Explicação dos dados**

|          Chave         |   Tipo  |                                                                Descrição                                                               |                                            Exemplo                                           |
|:----------------------:|:-------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|
|         `image`        |   URL   |                                                       Link para a imagem original                                                      |          [img](https://bienal-image-analyser.s3.amazonaws.com/base/Bienal10_12.jpg)          |
|      `yolo_image`      |   URL   |                                                   Link para a imagem criada pelo YOLO                                                  |             [img](https://bienal-image-analyser.s3.amazonaws.com/Bienal10_12.png)            |
|    `detectron_image`   |   URL   |                                                Link para a imagem criada pelo Detectron                                                |        [img](https://bienal-image-analyser.s3.amazonaws.com/detectron/Bienal10_12.png)       |
|    `dense_cap_image`   |   URL   |                                                   Link para a imagem com 10 captions                                                   |        [img](https://bienal-image-analyser.s3.amazonaws.com/dense_cap/Bienal10_12.jpg)       |
| `dense_cap_full_image` |   URL   |                                                Link para a imagem com todos os captions                                                | [img](https://bienal-image-analyser.s3.amazonaws.com/dense_cap/full_presenteamador1-741.png) |
|       `processed`      | Boolean |                                               Flag para marcar se a imagem foi processada                                              |                                       `true` ou `false`                                      |
|      `amazonRekog`     |   JSON  |                        Resultados da integração com o [AWS Recokgnition](https://aws.amazon.com/pt/rekognition/)                       |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#aws-recokgnition)                                      |
|       `ibmwatson`      |   JSON  |            Resultados da integração com o [IBM Visual Recognition](https://www.ibm.com/watson/services/visual-recognition/)            |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#ibm-visual-recognition)                                      |
|      `googlecloud`     |   JSON  |                          Resultados da integração com o [Google Vision API](https://cloud.google.com/vision/)                          |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#google-vision-api)                                      |
|    `microsoftazure`    |   JSON  | Resultados da integração com o [Azure Computer Vision](https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/) |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#azure-computer-vision)                                      |
|        `deepAi`        |   JSON  |                                  Resultados da integração com o [DeepAI](https://www.deeplearning.ai/)                                 |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#deepai)                                      |
|       `clarifai`       |   JSON  |                                    Resultados da integração com o [Clarifai](https://clarifai.com/)                                    |                                      Mais detalhes [aqui](https://github.com/outra-bienal/bienal-art-analyser/wiki/Documenta%C3%A7%C3%A3o-da-API#clarifai)                                      |

#### AWS Recokgnition

Existem 3 tipos de integração com o serviço: reconhecimento de rostos, reconhecimentos de celebridades e reconhecimento de objetos (labels). Para cada tipo, existe uma chave equivalente guardada no dicionário que possui a resposta original da API da AWS. As chaves são:

- `"faces"` - serializando os dados como [documentado na API da AWS](https://docs.aws.amazon.com/rekognition/latest/dg/API_DetectFaces.html)
- `"celebs"` - serializando os dados como [documentado na API da AWS](https://docs.aws.amazon.com/rekognition/latest/dg/API_RecognizeCelebrities.html)
- `"labels"` - serializando os dados como [documentado na API da AWS](https://docs.aws.amazon.com/rekognition/latest/dg/API_DetectLabels.html)

#### IBM Visual Recognition

Integramos ao serviço de classificação e reconhecimento de faces da IBM. Para acessar os resultados da API, as chaves são: 

- `"main"` - apenas um outro nome para a chave `images` como descripta na documentação da [API da IBM](https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/curl.html?curl#get-classify)
- `"faces"` - apenas um outro nome para a chave `images` como descripta na documentação da [API da IBM](https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/curl.html?curl#get-detect-faces)

#### Google Vision API

As chaves disponíveis são:

- `"webDetection"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-web)
- `"textAnnotations"` e `"fullTextAnnotation"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-fulltext)
- `"labelAnnotations"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-labels)
- `"cropHintsAnnotation"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-crop-hints)
- `"safeSearchAnnotation"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-safe-search)
- `"imagePropertiesAnnotation"`: como documentado na [API do Google](https://cloud.google.com/vision/docs/detecting-properties)

#### Azure Computer Vision

Para esta integração, temos uma única chave chamada `"main"` que possui um outro JSON com os resultados dos serviços como documentado na [API da Azure](https://westus.dev.cognitive.microsoft.com/docs/services/5adf991815e1060e6355ad44/operations/56f91f2e778daf14a499e1fa). Os dados e chaves disponíveis no JSON são:

- `"tags"`
- `"adult"`
- `"color"`
- `"faces"`
- `"categories"`
- `"description"`

#### DeepAI

Do DeepAI, utilizamos somente a [API DenseCap](https://deepai.org/machine-learning-model/densecap). Os resultados estão disponíveis dentro da chave `DenseCap` de acordo com o [formato documentado pela API](https://deepai.org/api-docs/#densecap).

#### Clarifai

Utilizamos os modelos General, Moderation, NSFW, Celebrities e Demographics para extração de dados. Para cada modelo, armazenamos o resultado em uma chave própria. Os dados estão formatados como:

- `"nsfw"` - JSON com os resultados retornados na chave `"data"` da [resposta orignial da API](https://clarifai.com/models/nsfw-image-recognition-model-e9576d86d2004ed1a38ba0cf39ecb4b1)
- `"general"` - JSON com os resultados retornados na chave `"data"` da [resposta orignial da API](https://clarifai.com/models/general-image-recognition-model-aaa03c23b3724a16a56b629203edc62c) 
- `"moderation"` - JSON com os resultados retornados na chave `"data"` da [resposta orignial da API](https://clarifai.com/models/moderation-image-recognition-model-d16f390eb32cad478c7ae150069bd2c6) 
- `"celebrities"` - JSON com os resultados retornados na chave `"data"` da [resposta orignial da API](https://clarifai.com/models/celebrity-image-recognition-model-e466caa0619f444ab97497640cefc4dc) 
- `"demographics"` - JSON com os resultados retornados na chave `"data"` da [resposta orignial da API](https://clarifai.com/models/demographics-image-recognition-model-c0c0ac362b03416da06ab3fa36fb58e3) 