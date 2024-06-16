## A seguir, as telas descritas programadas utilizando como software o VisualCode e linguagem Flutter:
### Tela de Apresentação;
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/3526ca3a-4d5c-4817-bef5-f075798e8041)
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/f1bbf40b-d8f5-4687-bc3b-092083a4a0da)
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/b760cb17-0539-4b64-a3be-eba1014320ed)

## IntroScreen
```dart
class _IntroScreenState extends State<IntroScreen> {
  PageController _controller = PageController();

  bool onLastPage = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          PageView(
            controller: _controller,
            onPageChanged: (index) {
              setState(() {
                onLastPage = (index == 2);
              });
            },
            children: [
              IntroPage1(),
              IntroPage2(),
              IntroPage3(),
            ],
          ),
```
>
> * Scaffold: Estrutura básica da página.
> * Stack: Sobrepõe widgets.
> * PageView: Permite a navegação entre páginas deslizando.
> * controller: _controller: Controla o PageView.
> * onPageChanged: Callback que atualiza o estado para verificar se estamos na última página.
> * children: Define as páginas que serão exibidas no PageView.

```dart
Container(
            alignment: Alignment(0, 0.75),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                //pular

                GestureDetector(
                  onTap: () {
                    _controller.jumpToPage(2);
                  },
                  child: Text('Pular'),
                ),

                SmoothPageIndicator(controller: _controller, count: 3),

                //Iniciar
                onLastPage ?
                GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                      MaterialPageRoute(builder: (context) {
                        return MainScreen();
                        },
                      ),
                    );
                  },
                  child: Text('Iniciar'),
                ) 
                //proximo
                : GestureDetector(
                  onTap: () {
                    _controller.nextPage(
                      duration: Duration(milliseconds: 500),
                      curve: Curves.easeIn,
                    );
                  },
                  child: Text('Proximo'),
                ),
              ],
            ),
          ),
```
> * Container: Define um contêiner alinhado.
> * Row: Organiza os widgets horizontalmente.
> * Botão "Pular": Pula diretamente para a última página.
> * SmoothPageIndicator: Mostra a posição atual no PageView.
> * Botão "Iniciar" e "Próximo": Navega para a tela principal ou para a próxima página, dependendo da página atual.

### Tela Home (sistema de busca e menu hambúrguer);
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/28e5dac2-34f9-4288-84c4-a0bf9c9f4621)
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/34df0b5f-4abc-4835-a8bf-0df44348360f)

Home_screen
```dart
      appBar: AppBar(
        title: Text(''),
        backgroundColor: Color(0xFF9B5DE5),
      ),
      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: <Widget>[
            DrawerHeader(
              decoration: BoxDecoration(
                color: Color.fromARGB(255, 180, 155, 212),
              ),
              //tentando acrescentar uma imagem no menu hamburguer
              child: Column(
                  children: [
                  Image.asset(
                    'images/geeks.png',
                    fit: BoxFit.cover,
                    width: 125, // largura img top
                    height: 125, // altura img top
                  ),
                  SizedBox(height: 8),
                ],
              ),
            ),
            ListTile(
              title: Text(
                'Saiba mais',
                style: TextStyle(
                  fontFamily: 'Biofit',
                  fontSize: 20,
                  fontWeight: FontWeight.bold,
                  color: Colors.black,
                ),
                ),
              onTap: () {
                Navigator.pop(context);
              },
            ),
            ListTile(
              title: Text(
                'Sobre nós',
                style: TextStyle(
                  fontFamily: 'Biofit',
                  fontSize: 20,
                  fontWeight: FontWeight.bold,
                  color: Colors.black,
              ),
              ),
              onTap: () {
                Navigator.pop(context); 
              },
            ),
          ],
        ),
      ),
```
> * Scaffold: Estrutura básica da página.
> * AppBar: Barra de aplicativo com título vazio e cor de fundo roxa.
> * Drawer: Menu lateral (hambúrguer) com opções de navegação.
> * ListView: Lista de itens no menu.
> * DrawerHeader: Cabeçalho do menu com uma imagem.
> * Image.asset: Exibe a imagem no cabeçalho do menu.
> * ListTile: Itens de menu com texto "Saiba mais" e "Sobre nós".
> * Navigator.pop: Fecha o menu lateral ao tocar em uma opção (Logo mais será criadas as telas "Saiba mais" e "Sobre nós").

### Tela detalhes;
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/138f6bc8-51e0-4c45-95fa-669d2e138af7)

## Detalhes_eventos
```dart
class DetalhesScreen extends StatefulWidget {
  final Evento eventos;
  const DetalhesScreen({super.key, required this.eventos});

  @override
  State<DetalhesScreen> createState() => _DetalhesScreenState();
}

class _DetalhesScreenState extends State<DetalhesScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.white,
      bottomNavigationBar: Container(
        padding: const EdgeInsets.all(10),
        child: Row(
          children: [
            Expanded(
              flex: 6,
              child: ElevatedButton(
                onPressed: () {},
                style: ElevatedButton.styleFrom(
                  backgroundColor: kprimaryColor,
                  foregroundColor: Colors.white,
                ),
                child: const Text(btnComprar),
              ),
            ),
```
> * DetalhesScreen: Define uma tela que exibe os detalhes de um evento.
> * StatefulWidget: Permite que a tela tenha um estado de mudança.
> * Evento eventos: Um parâmetro que contém os detalhes do evento.
> * Scaffold: Estrutura básica da tela.
> * Container: Define um contêiner.
> * Row: Organiza os widgets horizontalmente dentro do Container.
> * Expanded: Faz o botão ocupar o espaço horizontal.
> * ElevatedButton: Um botão com um texto e estilo.
> * style: Define o estilo do botão, incluindo a cor de fundo (kprimaryColor) e a cor do texto (Que são armazenadas em um arquivo de constantes).
> * child: Text(btnComprar): Texto do botão, constante.

```dart
body: SingleChildScrollView(
        child: Column(
          children: [
            Stack(
              children: [
                Positioned(
                  child: Container(
                    height: MediaQuery.of(context).size.width - 200,
                    decoration: BoxDecoration(
                      image: DecorationImage(
                        image: AssetImage(widget.eventos.imgEvento),
                        fit: BoxFit.fill,
                      ),
                    ),
                  ),
                ),
```
```dart
                Positioned(
                  top: 20,
                  left: 10,
                  right: 10,
                  child: Row(
                    children: [
                      IconButton(
                        onPressed: () => Navigator.pop(context),
                        style: IconButton.styleFrom(
                            backgroundColor: Colors.white,
                            shape: RoundedRectangleBorder(
                              borderRadius: BorderRadius.circular(15),
                            ),
                            fixedSize: const Size(50, 50)),
                        icon: const Icon(CupertinoIcons.chevron_back),
                      ),
                      const Spacer(),
                      IconButton(
                        onPressed: () {},
                        style: IconButton.styleFrom(
                            backgroundColor: Colors.white,
                            shape: RoundedRectangleBorder(
                              borderRadius: BorderRadius.circular(15),
                            ),
                            fixedSize: const Size(50, 50)),
                        icon: const Icon(Iconsax.notification),
                      ),
                    ],
                  ),
                ),
                Positioned(
                  left: 0,
                  right: 0,
                  top: MediaQuery.of(context).size.width - 220,
                  child: Container(
                    width: double.infinity,
                    padding: const EdgeInsets.all(20),
                    decoration: const BoxDecoration(
                      color: Colors.white,
                      borderRadius: BorderRadius.only(
                        topRight: Radius.circular(20),
                        topLeft: Radius.circular(20),
                      ),
                    ),
                  ),
                ),
              ],
            ),
```
```dart
            SizedBox(height: 20),
            Center(
              child: Container(
                width: 50,
                height: 5,
                decoration: BoxDecoration(
                  color: Colors.grey.shade300,
                  borderRadius: BorderRadius.circular(20),
                ),
              ),
            ),  
            SizedBox(height: 10),      
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 20),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    widget.eventos.eventoName,
                    style: const TextStyle(
                      fontSize: 24,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  const SizedBox(
                    height: 10,
                  ),
```
```dart
                  Row(
                    children: [
                      const Icon(
                        Iconsax.calendar,
                        size: 18,
                        color: Colors.grey,
                      ),
                      const SizedBox(
                        width: 5,
                      ),
                      Text(
                        widget.eventos.eventoData,
                        style: const TextStyle(
                          fontSize: 15,
                          color: Colors.grey,
                        ),
                      ),
                      const SizedBox(
                        width: 10,
                      ),
                      const Icon(
                        Iconsax.clock,
                        size: 18,
                        color: Colors.grey,
                      ),
                      const SizedBox(
                        width: 5,
                      ),
                      Text(
                        widget.eventos.horario,
                        style: const TextStyle(
                          fontSize: 15,
                          color: Colors.grey,
                        ),
                      ),
                     
                    ],
                  ),
                  const SizedBox(
                    height: 10,
                  ),
                  Text(
                    widget.eventos.eventoDescri,
                    textAlign: TextAlign.justify,
                    style: const TextStyle(
                      fontSize: 15,
                    ),
                  ),
                  const SizedBox(
                    height: 15,
                  ),
                  Text(
                    widget.eventos.eventoLocal,
                    textAlign: TextAlign.justify,
                    style: const TextStyle(
                      fontSize: 15,
                    ),
                  ),
                ],
              ),
            )

```
> * SingleChildScrollView: Permite rolagem do conteúdo para exibir mais informações do evento.
> * Column: Organiza os widgets verticalmente.
> * Stack: Sobrepõe widgets. Utilizado para sobrepor a imagem do evento e os ícones de navegação.
> * Positioned: Posiciona widgets em locais específicos dentro do Stack.
> * Imagem do Evento: Um Container com a imagem do evento.
> * Container Branco: Parte superior do contêiner branco abaixo da imagem.
> * SizedBox: Adiciona espaçamento entre os widgets.
> * Padding: Adiciona espaçamento ao redor do conteúdo principal.
> * Text: Exibe o nome do evento, data, horário, descrição e local.

### Tela Favoritos;
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/0b653d83-30d9-4b71-91bd-eed2fe826a6a)
## Favorito_screen
```dart
class FavoritosScreen extends StatelessWidget {
  final List<Evento> listaFavoritos;

  const FavoritosScreen({required this.listaFavoritos, Key? key})
      : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Padding(
        padding: const EdgeInsets.all(10.0),
        child: Column(
          children: [
            Row(
              children: [
                IconButton(
                  onPressed: () => Navigator.pop(context),
                  style: IconButton.styleFrom(
                    backgroundColor: Colors.white,
                    fixedSize: const Size(55, 55),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(15),
                    ),
                  ),
                  color: Colors.black,
                  icon: const Icon(CupertinoIcons.chevron_back),
                ),
                const Spacer(),
                const Text(
                  tituloFavoritos,
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const Spacer(),
                IconButton(
                  onPressed: () {},
                  style: IconButton.styleFrom(
                    backgroundColor: Colors.white,
                    fixedSize: const Size(55, 55),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(15),
                    ),
                  ),
                  color: Colors.black,
                  icon: const Icon(Iconsax.notification),
                ),
              ],
            ),
            Expanded(
              child: ListView.builder(
                itemCount: listaFavoritos.length,
                itemBuilder: (context, index) {
                  final evento = listaFavoritos[index];
                  return GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => DetalhesScreen(
                            eventos: evento,
                          ),
                        ),
                      );
                    },
                    child: ListTile(
                      leading: Image.asset(evento.imgEvento),
                      title: Text(evento.eventoName),
                      subtitle: Text(evento.eventoData),
                    ),
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
> * FavoritosScreen: Esta classe é uma que exibe uma lista de eventos favoritos.
> * listaFavoritos: É uma lista de objetos que é passada como parâmetro para a tela. Cada evento contém informações como imagem, nome e data do evento.
> * ListView.builder: Constrói uma lista de widgets de acordo com os itens na listaFavoritos.
> * GestureDetector: Permite que cada item da lista seja clicável.
> * Navigator.push: Navega para a tela de detalhes (DetalhesScreen) quando um item da lista é clicado, passando o evento correspondente como parâmetro.        > * ListTile: Widget que exibe conteúdo em uma linha, neste caso, exibindo a imagem do evento, nome do evento e data do evento.

### Tela "ver tudo"
![image](https://github.com/LenaMenezes/Projeto-Flutter-Geek/assets/127424225/abb5eed0-732d-43d5-b7c8-1a7b921ea6ba)

## All eventos screen

```dart
class FavoritosScreen extends StatelessWidget {
  final List<Evento> listaFavoritos;

  const FavoritosScreen({required this.listaFavoritos, Key? key})
      : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Padding(
        padding: const EdgeInsets.all(10.0),
        child: Column(
          children: [
            Row(
              children: [
                IconButton(
                  onPressed: () => Navigator.pop(context),
                  style: IconButton.styleFrom(
                    backgroundColor: Colors.white,
                    fixedSize: const Size(55, 55),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(15),
                    ),
                  ),
                  color: Colors.black,
                  icon: const Icon(CupertinoIcons.chevron_back),
                ),
                const Spacer(),
                const Text(
                  tituloFavoritos,
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const Spacer(),
                IconButton(
                  onPressed: () {},
                  style: IconButton.styleFrom(
                    backgroundColor: Colors.white,
                    fixedSize: const Size(55, 55),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(15),
                    ),
                  ),
                  color: Colors.black,
                  icon: const Icon(Iconsax.notification),
                ),
              ],
            ),
            Expanded(
              child: ListView.builder(
                itemCount: listaFavoritos.length,
                itemBuilder: (context, index) {
                  final evento = listaFavoritos[index];
                  return GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => DetalhesScreen(
                            eventos: evento,
                          ),
                        ),
                      );
                    },
                    child: ListTile(
                      leading: Image.asset(evento.imgEvento),
                      title: Text(evento.eventoName),
                      subtitle: Text(evento.eventoData),
                    ),
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

> A FavoritosScreen é a tela que mostra uma lista de eventos favoritos em um Scaffold com AppBar. Ela utiliza um ListView.builder para exibir cada evento como um ListTile, onde cada item pode ser clicado para ver mais detalhes (DetalhesScreen). A AppBar contém ícones de voltar e de notificação(que ja foram ultilizados anterior mente).

### Aplicativo rodando
https://github.com/lauracristinee/Projeto-Flutter-Geek/assets/127424225/186a8374-0740-4f36-8709-7cb551b50ab8

