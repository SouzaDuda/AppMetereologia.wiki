## Página Inicial

<p>  ㅤNesta página, há algumas informações a serem explicadas. O Usuário pode observar que a primeira coisa da tela é uma barra de pesquisa. Na qual deve ser colocada as informações de qual localidade ele quer observar o clima. <br>
 ㅤUm detalhe importante é que o nome da localidade deve estar em Inglês e indicar o país do lugar.Após pesquisar, O Ícone muda de acordo com o local, e as informações são apresentadas no Card de acordo com o título de cada um. Há também o Botão para a Página de Créditos da API.</p>

<h3>Protótipo > Aplicação > Resultado Final</h3>
<div align:center>
<img width="300" height="640" alt="Protótipo página inicial" src="https://github.com/user-attachments/assets/5cbfc454-b3af-46e9-8eba-c87b02f34083" display:inline-block; width:45%; margin: 5px;/>
<img width="400" height="640" alt="Protótipo página inicial" src="https://github.com/user-attachments/assets/f08b5162-ed5d-4e66-bc15-750d3dfd90fa" display:inline-block; width:45%; margin: 10px;/>
<br><br>
<img width="400" height="640" alt="Resultado Final, sem resultado da página inicial" src="https://github.com/SouzaDuda/AppMetereologia/blob/main/IMG_AppOpenMeteo/PagInicial/ImgBase.png" display:inline-block; width:45%; margin: 10px;/>
<img width="400" height="640" alt="Resultado Final, com resultado da página inicial" src="https://github.com/SouzaDuda/AppMetereologia/blob/main/IMG_AppOpenMeteo/PagInicial/ImgResultado.png" display:inline-block; width:45%; margin: 10px;/>
</div>
<br>

<h3>Codificação</h3>

<p> Partes do código, consideradas as mais importantes e essenciais comentadas.</p>

[Código Inteiro, main.dart](https://github.com/SouzaDuda/AppMetereologia/blob/main/openmeteo_app/lib/main.dart) <br>

```` dart

 import 'package:flutter/material.dart';
 import 'pag/background.dart';
 import 'pag/previsaosemanal.dart';
 import 'pag/creditos.dart';
 import 'api/openmeteo_service.dart';

 void main() {
  runApp(const MainPage());
 }

 class MainPage extends StatelessWidget {
  const MainPage({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: HomePage(),
    );
  }
 }

 class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
 }

 class _HomePageState extends State<HomePage> {
  final TextEditingController _cidadeController = TextEditingController();

  double? temperatura;
  double? vento;
  double? latitude;
  double? longitude;
  int? clima; // Weathercode

// ↑ Aqui será armazenado os dados da cidade digitada pelo usuário na barra de pesquisa.

  bool carregando = false;

  Future<void> buscarDados() async {
    final cidade = _cidadeController.text.trim();
    if (cidade.isEmpty) return;

    setState(() {
      carregando = true; // a bolinha vai aparecer e rodar
    });

    try {
      final dados = await OpenMeteoService().buscarPrevisao(cidade);

      setState(() {
        temperatura = dados['temperatura'];
        vento = dados['vento'];
        latitude = dados['latitude'];
        longitude = dados['longitude'];
        clima = dados['clima']/*?.toInt()*/; 
      });
    } finally {
      setState(() {
        carregando = false;
      });
    }
  }

// O método buscarDados vai exibir esses dados anteriormente armazenados 

  // Retorna emoji baseado no weathercode
  String emojiClima(int? clima) {
    if (clima == null) return "☀️";
    if (clima == 0) return "☀️";
    if (clima == 1 || clima == 2) return "🌤️";
    if (clima == 3) return "☁️";
    if (clima >= 45 && clima <= 48) return "🌫️";
    if ((clima >= 51 && clima <= 67) || (clima >= 80 && clima <= 82)) return "🌧️";
    if ((clima >= 71 && clima <= 77) || (clima >= 85 && clima <= 86)) return "❄️";
    if (clima >= 95) return "⛈️";
    return "☀️";
  }

// Aqui é uma série de condicionais, a API retorna números de acordo com o tempo do local digitado

````
--------------------------------------------------------------------------------
```` dart
Wrap(
                    alignment: WrapAlignment.center,
                    spacing: 10,
                    runSpacing: 10,
                    children: [
                      info("Temperatura: ${temperatura?.toStringAsFixed(1) ?? '--'} °C"),
                      info("Vento: ${vento?.toStringAsFixed(1) ?? '--'} km/h"),
                      info("Latitude: ${latitude ?? '--'}"),
                      info("Longitude: ${longitude ?? '--'}"),

// Uma concatenação para exibir os dados do buscarDados em seus respectivos lugares

````