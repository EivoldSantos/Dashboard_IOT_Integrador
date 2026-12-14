<div align="center">

<img src="dashboard_iot_integrador.png" width="160" alt="Dashboard IoT Integrador">

# Dashboard IoT · Biodigestor

App mobile para acompanhar os sensores de um **biodigestor** em tempo real, desenvolvido como Trabalho de Conclusão de Curso na Faculdade SENAI Félix Guisard.

</div>

> 🇺🇸 **English:** Expo / React Native dashboard for monitoring a biodigester's IoT sensors (temperature, humidity, pH, methane, pressure and flow), with an Express server that aggregates the sensor readings into chart-ready endpoints. College capstone project.

## O que monitora

Sete sensores: duas temperaturas, umidade relativa, pH, metano (CH4), pressão e vazão.

## Telas

- **Dashboard BI**: visão consolidada com indicadores e gráficos.
- **Monitoramento em tempo real**: evolução das leituras ao longo do tempo.
- **Saúde dos sensores**: estatísticas e status de cada sensor.
- **Análise de correlação** entre os parâmetros.
- **Sobre**: o sistema, os sensores e a equipe.

## Arquitetura

```
Sensores ──► API de coleta ──► Server/ (Express) ──► Dashboard/ (Expo)
```

| Pasta | Conteúdo |
|---|---|
| `Dashboard/` | App Expo (React Native, Expo Router, `react-native-chart-kit`) |
| `Server/` | Servidor Express que busca as leituras na API de coleta e expõe `/api/dashboard-bi`, `/api/sensores-temporal`, `/api/sensores-status`, `/api/sensores-estatisticas`, `/api/sensores-correlacao` e outros. Se a API de coleta não responder, usa dados de exemplo |

## Como rodar

```bash
# servidor (porta 3000)
cd Server
npm install
node Server.js

# app
cd ../Dashboard
npm install
npx expo start
```

No emulador Android o app procura o servidor em `10.0.2.2:3000`; no iOS, em `localhost:3000`. Para um celular físico, ajuste o IP em `Dashboard/hooks/useChartData.js`.

## Equipe

Projeto em grupo; este repositório é o meu fork do repositório da equipe, com a atualização para o dashboard do biodigestor.
