O Biciguia é um aplicativo web/mobile para navegação por bicicleta na cidade de São Paulo. É similar ao [Cómo Llego](http://comollego.ba.gob.ar/), de Buenos Aires.

### Convenções:
- Identação: 2 espaços
- Idioma do código: inglês
- Idioma da interface e documentação: português
- Separação entre código de interface (ui) e código de funcionamento interno (lib)
 - Em geral, o código em arquivos lib_*.js é mais simples e mais fácil de ser testado
- Usamos [Issues](https://github.com/biciguia/biciguia-frontend/issues) do GitHub para organizar tarefas

### Visão Geral
O projeto biciguia é composto pelos seguintes componentes principais:

- GeoCoder: [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim)

Como o Roteador trabalha com coordenadas de latitude e longitude, é preciso fazer a conversão de endereço para que os usuários possam fazer as requisições através de endereços textuais. O GeoCoder, responsável por essa tradução, recebe um texto que representa um trecho de endereço e retorna uma lista de endereços completos com os pontos de latitude e longitude associados. Usamos o serviço do próprio [openstreetmap.org](http://openstreetmap.org/) por enquanto.

- Roteador: [GraphHopper](https://graphhopper.com/)

O Roteador recebe dados de latitude e longitude de dois pontos no mapa (origem e destino) e retorna uma rota, que vai da origem até o destino e é representada por vários trechos de rota, cada um contando com coordenadas, instruções textuais, distância, estimativa de tempo, altitude, entre outras informações que possam ser relevantes. Temos um repositório específico para [issues do roteador](https://github.com/biciguia/biciguia-roteirizador/issues).

- Mapa: [Leaflet](http://leafletjs.com/)

O Leaflet é um mapa com um grande número de funcionalidades e plugins, com uma arquitetura bastante extensível e modificável. Possui funcionalidades para fazer praticamente tudo que você gostaria de fazer em um mapa. Nosso projeto também usa plugins do leaflet como [Leaflet.contextmenu](https://github.com/aratcliffe/Leaflet.contextmenu) e [Leaflet.Elevation](https://github.com/MrMufflon/Leaflet.Elevation).

- Testes: [QUnit](https://qunitjs.com/), [Sinon](http://sinonjs.org/) e [Blanket](http://blanketjs.org/)

Usamos o framework QUnit para definir e rodar os testes. Usamos plugins do QUnit para integrar o QUnit com o Grunt (e o Travis), para rodar os testes na linha de comando. Usamos o Sinon para realizar mock de funções e objetos durante os testes, e usamos o Blanket para verificar a cobertura de testes.

- Integração Contínua: [Travis CI](https://travis-ci.org/biciguia/biciguia-frontend) e [CodeClimate](https://codeclimate.com/github/biciguia/biciguia-frontend)

Usamos o Travis para rodar a suite de testes após cada commit, e usamos o Code Climate para estudar e identificar possíveis problemas no código.

- Bug tracking: [GitHub Issues](https://github.com/biciguia/biciguia-frontend/issues) e [Waffle.io](https://waffle.io/biciguia/biciguia-frontend)

O gerenciamento das atividades pertinentes ao projeto é, atualmente, feito através das issues do GitHub. Através delas, criamos as histórias, registramos seus pesos, prioridades e motivações. Usamos o waffle.io para ajudar a organizar as tarefas a serem feitas e acompanhar o progresso do projeto.

### Licença  
 O projeto é Open Source e opera sob a licença Mozilla Public License Version 2.0. Mais informações sobre a licença podem ser obtidas [aqui](https://github.com/biciguia/biciguia-frontend/blob/master/LICENSE).