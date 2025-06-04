# Integração com MIC Sistemas - Recepção de Ordens de Carregamento
***

## Objetivo
***
Definição de padrão de integração requerido pela MIC Sistemas para recepção de **Ordens de Carregamento**

## Detalhamento
***
A MIC Sistemas criou um padrão de API requerido para o **Operador Portuário** que deseja receber as Ordens de Carregamento via integração.

O Operador Portuário, que deseja que a MIC envie as Ordens de Carregamento via integração, **deverá construir uma API** seguindo o seguinte padrão para que a aplicação da MIC possa se conectar e enviar as OCs de forma automática.

Através dessa **API construída pelo Operador Portuário**, a **MIC Sistemas enviará as OCs** referentes ao Operador Portuário, no momento do cadastro no site da MIC pela transportadora.

Exemplo que requisição utilisando a ferramento cURL

```shell
curl -v \
  --url  http://localhost:8080/ordem-carregamento \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic YWRtaW46c2VjcmV0' \
  --data '{
  "numeroOc": 12345,
  "nomeEmpresa": "BANCO DO BRASIL SA",
  "cnpjEmpresa": "00.000.000/0001-91",
  "enderecoEmpresa": {
    "logradouro": "QUADRA SAUN QUADRA 5 BLOCO B TORRE I II III SN",
    "complemento": "ANDAR T I SL S101 A S",
    "bairro": "Asa Norte",
    "cidade": "Brasilia",
    "uf": "DF",
    "cep": "70040-912"
  },
  "numeroPedido": "1234567890",
  "numeroDi": "24/1234567-8",
  "codigoProduto": "112233",
  "nomeProduto": "Cloreto de potassio",
  "nomeTransportadora": "AZUL LINHAS AEREAS BRASILEIRAS S.A.",
  "cpfCnpjTransportadora": "09.296.295/0001-60",
  "placaCavalo": "ABC1234",
  "placaCarreta1": "ABC1234",
  "placaCarreta2": "ABC1234",
  "placaCarreta3": "ABC1234",
  "dataHoraOc": "2025-05-01T01:32:39.679Z",
  "situacao": "ATIVA",
  "navio": "POWER RANGER",
  "nomeMotorista": "Franz Kafka",
  "cpfMotorista": "488.840.840-83",
  "pesoMaximo": 35,
  "nomeDestinatario": "Agropecuaria Roncador Ltda",
  "cpfCnpjDestinatario": "03.144.060/0001-76",
  "enderecoDestinatario": {
    "logradouro": "QUADRA SAUN QUADRA 5 BLOCO B TORRE I II III SN",
    "complemento": "ANDAR T I SL S101 A S",
    "bairro": "Asa Norte",
    "cidade": "Brasilia",
    "uf": "DF",
    "cep": "70040-912"
  },
  "observacao": "Exemplo de observacao",
  "pdfOc": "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ZW5kc3RyZWFtCmVuZG9iagoxIDAgb2JqCjw8L1R5cGUgL1BhZ2VzCi9LaWRzIFszIDAgUiBdCi9Db3VudCAxCi9NZWRpYUJveCBbMCAwIDU5NS4wMCA4MDIuMDBdCj4+CmVuZG9iago1IDAgb2JqCjw8L1R5cGUgL0ZvbnQKL0Jhc2VGb250IC9IZWx2ZXRpY2EtQm9sZAovU3VidHlwZSAvVHlwZTEKL0VuY29kaW5nIC9XaW5BbnNpRW5jb2RpbmcKPj4KZW5kb2JqCjYgMCBvYmoKPDwvVHlwZSAvRm9udAovQmFzZUZvbnQgL0hlbHZldGljYQovU3VidHlwZSAvVHlwZTEKL0VuY29kaW5nIC9XaW5BbnNpRW5jb2RpbmcKPj4KZW5kb2JqCjIgMCBvYmoKPDwKL1Byb2NTZXQgWy9QREYgL1RleHQgL0ltYWdlQiAvSW1hZ2VDIC9JbWFnZUldCi9Gb250IDw8Ci9GMSA1IDAgUgovRjIgNiAwIFIKPj4KL1hPYmplY3QgPDwKPj4KPj4KZW5kb2JqCjcgMCBvYmoKPDwKL1Byb2R1Y2VyIChGUERGIDEuNTMpCi9DcmVhdGlvbkRhdGUgKEQ6MjAyNTA1MDQxMTE2NDMpCj4+CmVuZG9iago4IDAgb2JqCjw8Ci9UeXBlIC9DYXRhbG9nCi9QYWdlcyAxIDAgUgovT3BlbkFjdGlvbiBbMyAwIFIgL0ZpdEggbnVsbF0KL1BhZ2VMYXlvdXQgL09uZUNvbHVtbgo+PgplbmRvYmoKeHJlZgowIDkKMDAwMDAwMDAwMCA2NTUzNSBmIAowMDAwMDAxODE3IDAwMDAwIG4gCjAwMDAwMDIxMDEgMDAwMDAgbiAKMDAwMDAwMDAwOSAwMDAwMCBuIAowMDAwMDAwMDg3IDAwMDAwIG4gCjAwMDAwMDE5MDQgMDAwMDAgbiAKMDAwMDAwMjAwNSAwMDAwMCBuIAowMDAwMDAyMjE1IDAwMDAwIG4gCjAwMDAwMDIyOTEgMDAwMDAgbiAKdHJhaWxlcgo8PAovU2l6ZSA5Ci9Sb290IDggMCBSCi9JbmZvIDcgMCBSCj4+CnN0YXJ0eHJlZgoyMzk0CiUlRU9GCg=="
}'
```


A autenticação segue o padrão Basic Authentication.

A MIC espera um código de resposta HTTP **200**, sem corpo.

[Link para a documentação do modelo da API](https://app.swaggerhub.com/apis/micsistemas-9cd/OrdemCarregamento/1.0.0)

Arquivos do **Postman** de exemplo para testar se a API atende aos requisitos [colection](https://github.com/MIC-Sistemas/ordem-carregamento/blob/main/newman/collection.json) e [environment](https://github.com/MIC-Sistemas/ordem-carregamento/blob/main/newman/environment.json)

