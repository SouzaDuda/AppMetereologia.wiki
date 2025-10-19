## Open Meteo API

A Open Meteo API é uma plataforma gratuita e de código aberto que fornece previsões meteorológicas e dados climáticos históricos para qualquer ponto do planeta. Voltada para desenvolvedores, cientistas de dados e pesquisadores, ela se destaca pela facilidade de uso e por não exigir autenticação — ou seja, não há necessidade de chaves de API. Ela utiliza modelos meteorológicos de alta confiabilidade, como:

- **ECMWF** — Centro Europeu de Previsões Meteorológicas de Médio Prazo  
- **ICON** — Modelo do Serviço Meteorológico Alemão (DWD)  
- **GFS** — Modelo Global dos Estados Unidos  

<h3>Funcionalidades Principais</h3>

- Previsões horárias e diárias (temperatura, vento, chuva, nuvens, etc.)  
- Dados históricos e climático
- Informações sobre marés e ondas
- Previsão de energia solar e eólica
- Cobertura global com atualização constante



<h3> Como Funciona a API </h3>

A API funciona através de requisições HTTP (GET) simples.  
Por exemplo:

```url
https://api.open-meteo.com/v1/forecast?latitude=-23.55&longitude=-46.63&hourly=temperature_2m
```
<h4>DOCUMENTAÇÃO DA API </h4> 
https://open-meteo.com/en/docs

<h4>ACESSO À API </h4> 
https://open-meteo.com