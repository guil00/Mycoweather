# MycoWeather Brasil — v1.0

Painel estático de meteorologia e contexto ambiental para observação micológica geral.

## Publicação gratuita no GitHub Pages
1. Crie um repositório público no GitHub (por exemplo, `mycoweather`).
2. Envie todos os arquivos deste pacote para a raiz do repositório.
3. Em Settings → Pages, selecione Deploy from a branch, branch main, pasta /(root), e salve.
4. Aguarde o GitHub fornecer o endereço público do site.
5. No iPhone, abra esse endereço no Safari, toque Compartilhar → Adicionar à Tela de Início.

Não há servidor, instalação de bibliotecas, API key ou credenciais. O navegador consulta a Open-Meteo quando a página abre e faz novas consultas a cada 30 minutos enquanto está visível. Se a consulta falhar, a última resposta salva pode ser exibida, marcada como consulta salva. O aplicativo não monitora em segundo plano nem envia notificações com a página fechada.

## Dados
- Cidades: Geocoding API (filtro countryCode BR).
- Meteorologia: Forecast API (30 dias anteriores, 14 dias incluindo hoje).
- Dados passados são estimativas modeladas e não observações de pluviômetro.
- Umidade do solo estimada volumetricamente na camada 0–1 cm.
- Status ambiental: classificação meramente descritiva da umidade relativa do ar atual (baixa <45%, intermediária 45–74%, elevada >=75%). Esse recorte é uma convenção de interface, não um modelo biológico, não indica possibilidade de encontrar cogumelos nem chance de frutificação.
- Não há modelo para espécies, previsão de datas para busca, determinação de comestibilidade ou segurança de consumo.
- O exemplo ilustrativo é inteiramente sintético.

## Fontes
Open-Meteo (dados CC BY 4.0; agregações e visualização realizadas pelo aplicativo): https://open-meteo.com/
Documentação: https://open-meteo.com/en/docs e https://open-meteo.com/en/docs/geocoding-api
GitHub Pages: https://docs.github.com/pt/pages/getting-started-with-github-pages
