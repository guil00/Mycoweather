# MycoWeather Brasil — v1.2

Painel meteorológico estático para observação micológica geral. Sem API key, servidor próprio ou dependências externas.

## Publicação gratuita no GitHub Pages
1. Crie um repositório público (por exemplo, `mycoweather`) ou abra o repositório da versão anterior.
2. Envie os arquivos deste pacote para a raiz do repositório, substituindo os arquivos homônimos da v1.0.
3. Em Settings → Pages, selecione Deploy from a branch, branch main e pasta /(root).
4. Aguarde o GitHub fornecer o endereço público.
5. No iPhone, abra esse endereço no Safari, toque Compartilhar → Adicionar à Tela de Início.

O navegador consulta a Open-Meteo ao abrir e a cada 30 minutos enquanto a página estiver visível. Se a consulta falhar, a última resposta salva pode ser exibida, marcada como consulta salva. Não há monitoramento em segundo plano nem notificações com a página fechada.

## Novidades
- Contexto ambiental colorido, com cinco faixas descritivas em comparação com o mês anterior.
- Probabilidade máxima diária de precipitação e volume previsto na tela principal.
- Indicadores ambientais organizados em lista; gráfico, tabela e metodologia expansíveis.
- CSV com probabilidade de precipitação quando disponível.
- Cache e modo ilustrativo identificados explicitamente.

## Metodologia experimental
O resumo é uma síntese hidrometeorológica relativa ao histórico dos últimos 30 dias, não um modelo biológico: compara umidade do ar e solo no horário atual, balanço de precipitação e ET₀ dos sete dias completos anteriores, radiação, vento e ET₀ diários. As dimensões disponíveis são agregadas com pesos iguais como convenção de interface. A temperatura atual é comparada à média histórica do mesmo horário, separadamente, pois não existe um padrão térmico universal de frutificação. A escala descreve o contexto meteorológico relativo, não uma chance de ocorrência ou recomendação de momento para procurar espécies. Não se destina a identificar fungos ou orientar consumo.

O histórico contém estimativas de modelos meteorológicos, não medições de estação. A camada de solo é 0–1 cm. A probabilidade de precipitação é o máximo diário das probabilidades horárias retornado pela API; não é a probabilidade combinada ao longo do dia. Dados indisponíveis são exibidos com travessão. O modo ilustrativo é sintético.

## Fontes
Open-Meteo (CC BY 4.0; agregações e visualização pelo aplicativo): https://open-meteo.com/
Documentação: https://open-meteo.com/en/docs e https://open-meteo.com/en/docs/geocoding-api
GitHub Pages: https://docs.github.com/pt/pages/getting-started-with-github-pages

## Versão 1.2: índice experimental do grupo de referência

Acrescenta um painel independente, restrito a quatro espécies lignícolas não psicoativas: Lentinus crinitus, Trametes versicolor, Schizophyllum commune e Trametes sanguinea. Não há seleção de outros táxons.

O classificador utiliza um modelo de regressão logística regularizada e balanceada, ajustado a variáveis meteorológicas de dias com registros públicos de grau de pesquisa do iNaturalist e dias de referência sem registro, em células geográficas agregadas no Brasil durante 2024–2025. A meteorologia histórica é do Open-Meteo (ERA5-Seamless). Para cada data, o modelo considera mín/máx do ar, umidade diária, precipitação, ET₀, radiação, vento máximo e balanço climático dos sete dias completos anteriores.

Classes "Muito baixa" a "Muito alta" são os quintis do escore relativo à distribuição de referência, NÃO probabilidades de ocorrência. Dias sem registro não representam ausência de fungos. O painel não infere outras espécies, não apresenta locais de observações nem recomenda momentos de coleta. A avaliação temporal usa o ano de 2025 como teste após o ajuste em 2024; depois o modelo é ajustado em ambos os anos para a versão distribuída. Se a AUC for inferior a 0,55, se faltarem dados ou se houver extrapolação excessiva, o painel não mostra classificação. A validação não é municipal.

O arquivo model.js contém apenas parâmetros e metadados agregados, sem dados individuais das observações. O painel não usa o modelo em modo ilustrativo.
