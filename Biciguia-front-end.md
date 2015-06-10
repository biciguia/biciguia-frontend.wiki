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

### Visão Geral
O front-end do projeto biciguia é composto por 4 frentes principais:
- Dados do GeoCoder: [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim/)  
 Como o Roteador trabalha com coordenadas de latitude e longitude, é preciso fazer a conversão de endereço para que os usuários possam fazer as requisições através de endereços textuais. O GeoCoder, responsável por essa tradução, recebe um texto que representa um trecho de endereço e retorna uma lista de endereços completos com os pontos de latitude e longitude associados.

- Dados do Roteador: [GraphHopper](https://graphhopper.com/)  
 O Roteador cria a rota (completar).

- Interação com o Mapa: [Leaflet](http://leafletjs.com/)  
 O Mapa mostra os dados.

- Testes de Unidade: [SinonJS](http://sinonjs.org/)  
 Os testes garantem o funcionamento.

### Dados do GeoCoder
- Arquivos relacionados:
 - ui_nominatim.js
 - lib_nominatim.js
- Procedimentos envolvidos:
 - Captar o endereço digitado pelo usuário
 - Usar o endereço captado para montar uma chamada para a API do GeoCoder
 - Realizar a chamada, analisar o retorno e extrair as coordenadas do endereço

### Dados do Roteador
- Arquivos relacionados:
 - lib_routes.js
- Procedimentos envolvidos:
 - Captar as coordenadas de origem e destino retornadas pelo GeoCoder
 - Usar as coordenadas para montar uma chamada para a API do roteador
 - Realizar a chamada, analisar o retorno e extrair os dados da rota gerada

### Interação com o Mapa

### Testes de Unidade

### ToWrite:
- CodeClimate
- Waffle.io
- GitHub Issues
- Travis
- License