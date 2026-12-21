# Panorama da Dengue — Zoonoses Itajaí

Painel estático em HTML, com Leaflet e Chart.js. Esta versão **não consulta a camada individual do SINAN** e não contém dados de pacientes. O mapa usa polígonos administrativos de bairros, e os indicadores são carregados de `dados_agregados.json` na raiz do site. O estado inicial não apresenta dados fictícios.

## Atualização dos dados

1. Em ambiente institucional autorizado, cruzar as notificações com os bairros, consolidar por ano epidemiológico (semana domingo a sábado, SE 1 contém 4 de janeiro) e mês civil, e calcular os indicadores segundo a metodologia validada pela Vigilância Epidemiológica.
2. Publicar somente estatísticas previamente aprovadas, sem coordenadas de casos, datas individuais, endereços, identificadores, ou qualquer registro individual. Restringir a camada original no ArcGIS Enterprise. Não inserir tokens ou credenciais no HTML.
3. Aplicar controle de divulgação, incluindo supressão complementar para evitar reidentificação por diferenças entre totais e recortes. O limite mínimo de 10 é uma proteção adicional, **não** uma garantia de anonimato. O painel aceita `null` para valores suprimidos ou não publicados; `0` significa zero efetivamente aprovado. Não converter ausência de informação em zero.
4. Substituir `dados_agregados.json` pelos totais aprovados. Validar todas as combinações dos filtros e a atualização após o deploy. O painel não calcula novos totais a partir de recortes suprimidos.

## Formato do JSON

Este é um exemplo **meramente ilustrativo**, com números inventados, não destinado à publicação como dado real:

```json
{
  "versao": 1,
  "periodo_disponivel": "Período aprovado pela Vigilância",
  "periodos": [
    {
      "ano": 2026,
      "indicadores": {"notificados": 150, "provaveis": 100, "positivos": 70},
      "mensal": [{"mes": "2026-01", "notificados": 150}],
      "bairros": [
        {
          "nome": "BARRA DO RIO",
          "notificados": 50,
          "indicadores": {"notificados": 50, "provaveis": 30, "positivos": 20},
          "mensal": [{"mes": "2026-01", "notificados": 50}]
        },
        {"nome": "CENTRO", "notificados": null}
      ]
    }
  ]
}
```

- Cada período deve ser único. `ano` pode ser um ano de quatro dígitos ou `"todos"`, caso o consolidado multianual tenha sido aprovado à parte.
- Cada série mensal aceita `mes` no formato `AAAA-MM` e `notificados` inteiro não negativo (zero ou pelo menos dez) ou `null`.
- Cada bairro deve coincidir com um nome do GeoJSON administrativo. A contagem é necessária; `indicadores` e `mensal` são opcionais, mas precisam ser fornecidos juntos para habilitar o filtro por bairro. Não incluir detalhes quando não puderem ser divulgados.
- Ausência de um bairro ou valor `null` significa não divulgado, nunca zero. A legenda diferencia a ausência de informação.
- Não publicar um agregado que permita reconstruir uma contagem protegida a partir de outros recortes.

A seleção de um bairro, a evolução temporal e os indicadores dependem da publicação dos recortes correspondentes no arquivo agregado. A versão não oferece consulta individual ou autenticação do SINAN.
