# Biciguia front-end

## Convenções:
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

## Visão Geral
O front-end do projeto biciguia é composto por 4 frentes principais:
- Dados do GeoCoder: [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim/)
 - Captar o endereço digitado pelo usuário
 - Usar o endereço captado para montar uma chamada para a API do GeoCoder
 - Realizar a chamada, analisar o retorno e extrair as coordenadas do endereço
 - Arquivos relacionados: ui_nominatim.js e lib_nominatim.js
- Dados do Roteador: [GraphHopper](https://graphhopper.com/)
 - Captar as coordenadas de origem e destino retornadas pelo GeoCoder
 - Usar as coordenadas para montar uma chamada para a API do roteador
 - Realizar a chamada, analisar o retorno e extrair os dados da rota gerada
 - Arquivos relacionados: lib_routes.js
- Interação com o Mapa: [Leaflet](http://leafletjs.com/)
- Testes de Unidade: [SinonJS](http://sinonjs.org/)

## Dados do GeoCoder
Os dados do GeoCoder são manipulados

## ToWrite:
- CodeClimate
- Waffle.io
- GitHub Issues
- Travis
- License