# Panorama da Dengue — Zoonoses Itajaí

Painel estático HTML, Leaflet e Chart.js. A tela principal (`index.html`) foi conectada à view pública do SINAN no GeoItajaí. A atualização ocorre ao abrir o painel, selecionar um ano ainda não consultado ou usar o botão Atualizar. Nenhuma credencial é inserida no HTML.

## Fonte e consultas

- View: `geo_atualizado_SINAN_view_publico/FeatureServer/0` no ArcGIS Server de Itajaí.
- Contagens agregadas no servidor por ano epidemiológico (domingo a sábado; a SE 1 contém 4 de janeiro) e mês civil.
- Notificações: registros no intervalo epidemiológico selecionado. Positivos: códigos 10, 11 e 12. Prováveis: classificação positiva ou ausente, conforme o painel de referência. A metodologia deve ser validada pela Vigilância Epidemiológica.
- Cruzamento por polígono de bairro com consulta estatística espacial no servidor. Nenhum registro individual, endereço, coordenada de paciente ou identificador é solicitado ou renderizado.
- O clique no mapa/ranking destaca o bairro; o gráfico temporal e os indicadores continuam municipais.
- Consultas de bairros em lotes de quatro. A ausência de registros georreferenciados ou fora dos bairros pode causar diferenças entre os totais municipais e os do mapa.

## Controle de divulgação

A consulta usa `HAVING COUNT(objectid) >= 10`; contagens não publicadas são exibidas como indisponíveis, sem presumir zero. O painel aplica supressão complementar em séries com uma única categoria omitida e não exibe diferenças pequenas entre indicadores aninhados. O limite mínimo não garante anonimato; a equipe responsável deve revisar as permissões e os recortes antes de publicar. Não altere o compartilhamento da camada original nem adicione tokens ou dados individuais ao repositório.

O arquivo `dados_agregados.json` é mantido apenas para compatibilidade com a versão anterior. O painel SINAN separado (`painel_sinan.html`) não foi alterado por esta atualização.
