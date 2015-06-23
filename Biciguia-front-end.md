# Biciguia front-end

### Convenções:
- Identação: 2 linhas
- Idioma:
 - Variáveis: inglês
 - Funções: inglês
 - Comentários no código: inglês
 - Log do projeto: inglês
 - Interface: português
 - Documentação: português
- Separação entre código de interface (ui) e código de funcionamento interno (lib)
 - Exemplo: ui_weather.js e lib_weather.js
- Gerenciamento de atividades: GitHub Issues

### Visão Geral
O front-end do projeto biciguia é composto por 4 frentes principais:
- Dados do GeoCoder: [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim/)  
 Como o Roteador trabalha com coordenadas de latitude e longitude, é preciso fazer a conversão de endereço para que os usuários possam fazer as requisições através de endereços textuais. O GeoCoder, responsável por essa tradução, recebe um texto que representa um trecho de endereço e retorna uma lista de endereços completos com os pontos de latitude e longitude associados.

- Dados do Roteador: [GraphHopper](https://graphhopper.com/)  
 O Roteador recebe dados de latitude e longitude de dois pontos no mapa (origem e destino) e retorna uma rota, que vai da origem até o destino e é representada por vários trechos de rota (posteriormente desenhados no mapa através do Leaflet), cada um contando com coordenadas, instruções textuais, distância, estimativa de tempo, altitude, entre outras informações que possam ser relevantes.

- Interação com o Mapa: [Leaflet](http://leafletjs.com/)  
 O Mapa é o coração do projeto, uma vez que traz a representação visual de todos os resultados apresentados pelo sistema e ainda permite uma interação mais dinâmica para o usuário, servindo como alternativa ao método textual de entrada dos dados. Para garantir todas essas possibilidades de implementações, estamos usando a biblioteca Leaflet, que encapsula as funções de manipulação de mapas usadas desde a renderização em si até a implementação das funcionalidades mais específicas, como  a definição de endereços com o click do mouse e a inclusão dos pinos, usados para marcador endereços, segmentos de reta, desenhados para mostrar a rota no mapa).

- Testes de Unidade: [QUnit](https://qunitjs.com/) e [SinonJS](http://sinonjs.org/)  
 Os testes de unidade ajudam a garantir o funcionamento de todas as funções do projeto, tornando fácil a localização de erros e a identificação de mudanças que possam ter causado um eventual comportamento indesejado no sistema. O número de ferramentas de criação de testes para JavaScript disponíveis atualmente é bem limitado, mas o framework QUnit, até o momento, supriu eficientemente as necessidades do time com relação a testes de unidade. Para complementar o funcionamento do QUnit, dando suporte a mocks, utilizamos uma biblioteca chamada SinonJS.  

### Dados do GeoCoder
- Arquivos relacionados:
 - ui_nominatim.js
 - lib_nominatim.js
- Procedimentos envolvidos:
 - Captar o endereço digitado pelo usuário
 - Usar o endereço captado para montar uma chamada para a API do GeoCoder
 - Realizar a chamada, analisar o retorno e extrair as coordenadas do endereço

### Dados do GeoCoder
- Arquivos relacionados:
 - libs/ui_nominatim.js
 - libs/lib_nominatim.js
- Procedimentos envolvidos:
 - Captar o endereço digitado pelo usuário
 - Usar o endereço captado para montar uma chamada para a API do GeoCoder
 - Realizar a chamada, analisar o retorno e extrair as coordenadas do endereço

### Dados do Roteador
- Arquivos relacionados:
 - libs/ui_route.js
 - libs/lib_route.js
- Procedimentos envolvidos:
 - Captar as coordenadas de origem e destino retornadas pelo GeoCoder
 - Usar as coordenadas para montar uma chamada para a API do roteador
 - Realizar a chamada, analisar o retorno e extrair os dados da rota gerada

### Interação com o Mapa
- Arquivos relacionados:
 - libs/lib_map.js
- Procedimentos envolvidos:
 - Permitir a definição de pontos de origem e destino no mapa através de um menu de contexto
 - Criar e posicionar pinos marcadores de endereço (markers)
 - Desenhar e gerenciar segmentos de reta que, juntos, representa a rota

### Testes de Unidade
- Arquivos relacionados:
 - tests/tests_index.html
 - tests/tests_address.js
 - tests/tests_map.js
 - tests/tests_misc.js
 - tests/tests_nominatim.js
 - tests/tests_route.js
 - tests/tests_weather.js
- Procedimentos envolvidos:
 - Simular chamadas de funções conhecidas e analisar seu resultado
 - Através da análise, julgar se o comportamento está correto ou não

### GitHub Issues e Waffle.io  
 O gerenciamento das atividades pertinentes ao projeto é, atualmente, feito através das issues do GitHub. Através delas, criamos as histórias, registramos seus pesos, prioridades e motivações, além de podermos gerenciar seu estado (aberta, fechada) e criar conversas e discussões específicas em cada issue. Para expandir as possibilidades dentro do modelo de desenvolvimento ágil, usamos o Waffle.io, uma ferramenta que cria uma solução interativa de gerenciamento de projetos em cima das issues do GitHub, mantendo um painel digital semelhante a um Kanban. 

### Licença  
 O projeto é Open Source e opera sob a licença Mozilla Public License Version 2.0. Mais informações sobre a licença podem ser obtidas [aqui](https://github.com/biciguia/biciguia-frontend/blob/master/LICENSE).

### ToWrite:
- CodeClimate
- Travis