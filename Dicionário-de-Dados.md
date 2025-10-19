
## Tabela Dicionário de Dados
<p>Tabela de Dados Utilizados para o desenvolvimento da Aplicação</p>

Nome | Identificação JSON | Tipo | Descrição
-- | -- | -- | --
Latitude | latitude | Número (float) | Latitude da localização consultada
Longitude | longitude | Número (float) | Longitude da localização consultada
Tempo de geração | generationtime_ms | Número (float) | Tempo gasto pelo servidor para gerar a resposta, em milissegundos
Fuso horário (offset) | utc_offset_seconds | Número (int) | Diferença em segundos entre UTC e o fuso horário local
Fuso horário | timezone | String | Nome do fuso horário utilizado nos dados
Unidades horárias | hourly_units | Objeto | Indica as unidades de medida usadas nas variáveis horárias
Dados horários | hourly | Objeto | Contém listas de horários e valores de variáveis meteorológicas
Horário | hourly.time[] | Lista (string) | Lista de horários em formato ISO 8601
Temperatura a 2m | hourly.temperature_2m[] | Lista (float) | Temperatura do ar a 2 metros do solo, em °C
Precipitação | hourly.precipitation[] | Lista (float) | Precipitação total prevista por hora (mm)
Velocidade do vento | hourly.wind_speed_10m[] | Lista (float) | Velocidade do vento a 10 metros do solo (m/s)

</body></html><!--EndFragment-->
</body>
</html>