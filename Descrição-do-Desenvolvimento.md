# Códigos 

## Main Dart

``` Dart
import 'package:flutter/material.dart';
import 'Biography.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: LoadingScreen(), // Define a LoadingScreen como tela inicial
    );
  }
}

class LoadingScreen extends StatefulWidget {
  @override
  _LoadingScreenState createState() => _LoadingScreenState();
}

class _LoadingScreenState extends State<LoadingScreen>
    with TickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _animation;

  @override
  void initState() {
    super.initState();

    _controller = AnimationController(
      duration: const Duration(seconds: 2),
      vsync: this,
    );
    _animation = CurvedAnimation(parent: _controller, curve: Curves.easeIn);

    _controller.forward();

    Future.delayed(Duration(seconds: 5), () {
      _controller.reverse().then((_) {
        Navigator.of(context).pushReplacement(
          MaterialPageRoute(builder: (context) => BiographyScreen()),
        );
      });
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        fit: StackFit.expand,
        children: [
          // Imagem de fundo com URL
          Image.network(
            'https://www.dropbox.com/scl/fi/6tq4l8ktgpdmjeofm9i7l/images.jpg?rlkey=7axde64bu472fi3m0gmzsbec2&st=i417wcrj&raw=1',
            fit: BoxFit.cover,
          ),
          // Camada escurecida
          Container(
            color: Colors.black.withOpacity(0.6),
          ),
          // Conteúdo principal da tela de carregamento
          Center(
            child: FadeTransition(
              opacity: _animation,
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  // Imagem central
                  Image.network(
                    'https://www.dropbox.com/scl/fi/gtk4upktuoe3a4ndujt3a/92d5b2f4-4b69-4d87-8614-4014132ef204.jpg?rlkey=5lvrye0zhc5itxoy37n7nq3vj&st=rvt596og&raw=1',
                    width: 150,
                    height: 150,
                  ),
                  SizedBox(height: 20),
                  // Título
                  Text(
                    'Hans Zimmer',
                    style: TextStyle(
                      fontSize: 24,
                      color: Colors.white,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }
}

```

***
- **A tela de carregamento é uma tela inicial de introdução do app com uma animação de transição suave, exibindo imagens e um título. O efeito visual é um fade-in na imagem e no título "Hans Zimmer", e após 5 segundos, a tela navega automaticamente para a próxima tela (BiographyScreen).**

## Tela Biografia

``` Dart
import 'package:flutter/material.dart';
import 'Musicas.dart';
import 'Empresas.dart';

class BiographyScreen extends StatefulWidget {
  @override
  _BiographyScreenState createState() => _BiographyScreenState();
}

class _BiographyScreenState extends State<BiographyScreen> {
  // URL das imagens e textos
  final String composerImageUrl =
      'https://www.dropbox.com/scl/fi/gtk4upktuoe3a4ndujt3a/92d5b2f4-4b69-4d87-8614-4014132ef204.jpg?rlkey=5lvrye0zhc5itxoy37n7nq3vj&st=rvt596og&raw=1';
  final String backgroundImageUrl =
      'https://www.dropbox.com/scl/fi/q4n238b5iqrd2qfltdw8h/download.jpg?rlkey=zf4fasbven2ouyb6d73wu93r9&st=av2wd5tx&raw=1';

  final String composerName = 'HANS ZIMMER';
  final String composerTitle = 'COMPOSITOR';

  final String biographyText =
      'Hans Zimmer é um renomado compositor e produtor musical alemão, conhecido por suas trilhas sonoras icônicas em filmes. Nascido em 12 de setembro de 1957, em Frankfurt, ele começou sua carreira na música trabalhando em jingles publicitários e na música pop antes de se dedicar ao cinema.';

  final String riseTitle = 'Ascensão';
  final String riseText =
      'Zimmer ganhou destaque na década de 1980, especialmente com a trilha sonora de "Rain Man". Desde então, ele compôs para uma variedade de filmes de grande sucesso, incluindo "O Rei Leão", "Gladiador", "A Origem", "Interestelar" e a série "Batman" dirigida por Christopher Nolan. Seu estilo combina elementos orquestrais tradicionais com tecnologia moderna, criando sonoridades envolventes e emocionais.';

  // Definindo qual tela exibir
  int _currentIndex = 0;

  final List<Widget> _screens = [
    BiographyContent(), // A tela da biografia
    MusicasScreen(), // Tela de músicas
    EmpresasScreen(), // Tela de empresas
  ];

  void _onTabTapped(int index) {
    setState(() {
      _currentIndex = index;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      appBar: AppBar(
        backgroundColor: Colors.black,
      ),
      body: _screens[_currentIndex], // Exibe a tela com base no índice
      // Barra de navegação inferior
      bottomNavigationBar: BottomNavigationBar(
        backgroundColor: Colors.black,
        currentIndex: _currentIndex,
        onTap: _onTabTapped,
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.person, color: Colors.white),
            label: 'Biografia',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.music_note, color: Colors.white),
            label: 'Músicas',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.business, color: Colors.white),
            label: 'Empresas',
          ),
        ],
      ),
    );
  }
}

class BiographyContent extends StatelessWidget {
  final String composerImageUrl =
      'https://www.dropbox.com/scl/fi/gtk4upktuoe3a4ndujt3a/92d5b2f4-4b69-4d87-8614-4014132ef204.jpg?rlkey=5lvrye0zhc5itxoy37n7nq3vj&st=rvt596og&raw=1';
  final String composerName = 'HANS ZIMMER';
  final String composerTitle = 'COMPOSITOR';
  final String biographyText =
      'Hans Zimmer é um renomado compositor e produtor musical alemão, conhecido por suas trilhas sonoras icônicas em filmes. Nascido em 12 de setembro de 1957, em Frankfurt, ele começou sua carreira na música trabalhando em jingles publicitários e na música pop antes de se dedicar ao cinema.';

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // Imagem e título do compositor
        Container(
          color: Colors.grey[800],
          padding: EdgeInsets.symmetric(vertical: 20),
          child: Column(
            children: [
              Image.network(
                composerImageUrl,
                width: 150,
                height: 150,
                fit: BoxFit.cover,
              ),
              SizedBox(height: 10),
              Text(
                composerName,
                style: TextStyle(
                  fontSize: 20,
                  color: Colors.white,
                  fontWeight: FontWeight.bold,
                ),
              ),
              Text(
                composerTitle,
                style: TextStyle(
                  fontSize: 16,
                  color: Colors.white70,
                ),
              ),
            ],
          ),
        ),
        // Texto de Biografia e Ascensão
        Expanded(
          child: Container(
            padding: EdgeInsets.all(16),
            decoration: BoxDecoration(
              image: DecorationImage(
                image: NetworkImage(
                    'https://www.dropbox.com/scl/fi/q4n238b5iqrd2qfltdw8h/download.jpg?rlkey=zf4fasbven2ouyb6d73wu93r9&st=av2wd5tx&raw=1'),
                fit: BoxFit.cover,
                colorFilter: ColorFilter.mode(
                  Colors.black.withOpacity(0.5),
                  BlendMode.darken,
                ),
              ),
            ),
            child: SingleChildScrollView(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  SizedBox(height: 10),
                  Text(
                    biographyText,
                    style: TextStyle(
                      fontSize: 16,
                      color: Colors.white,
                    ),
                  ),
                  SizedBox(height: 20),
                  // Seção de Ascensão
                  Text(
                    'Ascensão',
                    style: TextStyle(
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                      color: Colors.blue,
                    ),
                  ),
                  SizedBox(height: 10),
                  Text(
                    'Zimmer ganhou destaque na década de 1980, especialmente com a trilha sonora de "Rain Man".',
                    style: TextStyle(
                      fontSize: 16,
                      color: Colors.white,
                    ),
                  ),
                ],
              ),
            ),
          ),
        ),
      ],
    );
  }
}

```

***
**O aplicativo começa com uma tela de biografia que exibe:**

- **A imagem de Hans Zimmer e seu nome/título.**
- **Texto explicativo sobre sua biografia e ascensão ao sucesso.**
- **A tela possui uma barra de navegação inferior para alternar entre a biografia, músicas e empresas associadas ao compositor.**

## Tela Empresas

``` Dart
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: EmpresasScreen(),
    );
  }
}

class EmpresasScreen extends StatelessWidget {
  // Informações sobre as empresas
  final List<Company> companies = [
    Company(
      name: "Remote Control Productions",
      description:
          "Estúdio fundado por Hans Zimmer, que se tornou um importante centro de composição para trilhas sonoras. A empresa abriga vários compositores e músicos que colaboram em projetos de filmes e jogos.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/99002ofjsi19e2w68xk7j/377647785-cf865750-49c2-40be-91cd-dbd8f53088e4-removebg-preview.png?rlkey=k1l0zd8moivcl2hz66vj8c9au&st=filzjhef&raw=1",
      websiteUrl: "https://www.remotecontrolproductions.com/",
    ),
    Company(
      name: "Warner Bros.",
      description:
          "Inclui a trilogia 'Batman' de Christopher Nolan e 'Harry Potter', onde a música de Zimmer ajudou a criar a atmosfera emocional dos filmes.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/f6n4qp0fck7leym3lowib/377638703-f3199a63-47af-4d40-8b4f-03c434225b30-removebg-preview.png?rlkey=t2xd3vvsgob7j677w7xhe7qgb&st=30uwkp2k&raw=1",
      websiteUrl: "https://www.warnerbros.com/",
    ),
    Company(
      name: "Disney",
      description:
          "A trilha sonora de O Rei Leão (1994) é uma das mais conhecidas e aclamadas, tendo recebido vários prêmios, incluindo um Oscar.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/hikc2kboroh05uhrjn9cr/377639227-da6a9342-ffde-404d-a798-3beb10778fb3.jpg?rlkey=ww2ndjwogk8r4c9dsv2uah34o&st=jtn1gfdb&raw=1",
      websiteUrl: "https://www.disney.com.br/",
    ),
    Company(
      name: "DreamWorks",
      description:
          "Composições para Gladiador e a série Shrek, que mescla humor e emoção.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/nnldcei8b6e2dv5f36siq/377640929-34eaa7b7-de47-436d-b438-6f9a19186481.jpg?rlkey=b3twkym44qx0yyw6aanhxkr09&st=jkon5zxl&raw=1",
      websiteUrl: "https://www.dreamworks.com/",
    ),
    Company(
      name: "20th Century Fox",
      description:
          " Inclui colaborações em filmes como O Código Da Vinci e A Origem.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/ork2uyiy1pcv11wd2f3lw/377641714-09970339-f1ba-4574-a22c-7a31943cbbf2.jpg?rlkey=1bdc49qdzwhkf6fl6h2dsisco&st=691g55l8&raw=1",
      websiteUrl: "https://www.20thcenturystudios.com/",
    ),
    Company(
      name: "Universal Pictures",
      description:
          "Trabalhos em trilhas sonoras para filmes de ação e aventura, incluindo O Código Da Vinci.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/a01tj6bw7gp1hirhip7c8/377642091-f18b215a-41b1-4fed-a737-a64a0ced8f0a.jpg?rlkey=f0amry1xrpvrquj7lkjvij9ly&st=sf9tjahe&raw=1",
      websiteUrl: "https://www.universalpictures.com/",
    ),
    Company(
      name: "Columbia Pictures",
      description:
          "Trabalhos em filmes como A Última Fronteira e A Guerra do Fogo.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/y4oi17ouj60g6f63h6jv4/377643295-787ffa55-f8d5-4155-87f1-27449c474403.jpg?rlkey=pigpvnmbgr595jw8fh3an0uvn&st=r0ok5waa&raw=1",
      websiteUrl: "https://www.sonypictures.com/",
    ),
    Company(
      name: "New Line Cinema",
      description:
          "Colaborações com outros compositores na trilha sonora dos filmes.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/virf8950q846n8tgydihg/377645137-fe21b5f0-638f-4390-b257-07faf499fd42.png?rlkey=6wnc41sy26i80g6cdxxf26dwr&st=an5zs8zl&raw=1",
      websiteUrl:
          "https://www.warnerbros.com/company/divisions/motion-pictures",
    ),
    Company(
      name: "Paramount Pictures",
      description:
          "Trabalhos em trilhas sonoras para filmes de ação e aventura.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/xeyzbbb3asoissm5pji2z/377643869-7e236349-c27b-477f-8852-6066d66665df-removebg-preview.png?rlkey=87y6pccalac26i8xtmzsooq7x&st=k021cglc&raw=1",
      websiteUrl: "https://www.paramountpictures.com/",
    ),
    Company(
      name: "Sony Pictures Entertainment",
      description:
          "Trabalhos variados, incluindo trilhas sonoras para filmes de ação e drama.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/ackkzsu8h7qz69cizavjl/377645662-099ec290-0934-4d65-bdd2-58e2bd89f6c0-removebg-preview.png?rlkey=9qytoa8xl6euunjdf0t0b031l&st=3mwrzcw4&raw=1",
      websiteUrl: "https://www.sonypictures.com/",
    ),
    Company(
      name: "Activision",
      description:
          "Composição para Call of Duty: Modern Warfare 2, onde sua música ajudou a intensificar a experiência de jogo.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/pd26lq09icx57j2bch7vg/377648667-53b750a5-f262-4523-bf58-ac63fea23a5e.png?rlkey=wye5lwwrz3oua4yeomuhvtkjx&st=urphe5p9&raw=1",
      websiteUrl: "https://www.activision.com/",
    ),
    Company(
      name: "Interscope Records",
      description:
          "Trabalhos em trilhas sonoras e colaborações musicais com artistas",
      logoUrl:
          "https://www.dropbox.com/scl/fi/s0w1qp9v944rsr092o3bk/377648031-10f4312e-56b9-4a39-ba8b-21d5aeeb52cc-removebg-preview.png?rlkey=t1mo7juq7xtf3bji6b6296zi1&st=iwaz5u91&raw=1",
      websiteUrl:
          "https://interscope.com/?srsltid=AfmBOoqIdEWB_5OjzueeS9fC7XqtIsiz58mn_ruLwssC60k4cvwt02F7",
    ),
    Company(
      name: "Ubisoft",
      description:
          "Participação na trilha sonora do filme Assassin’s Creed, que é baseado na popular série de jogos.",
      logoUrl:
          "https://www.dropbox.com/scl/fi/mpo8tvn3ufm743810cqhs/377648732-68d9b3fd-c8c0-479e-9187-dc377c0ae085-removebg-preview.png?rlkey=xuigpu3bw2gblo610fdyi4y2k&st=ch49lmyh&raw=1",
      websiteUrl: "https://www.ubisoft.com/pt-br/",
    ),
  ];

  // Função para abrir a URL
  void _launchURL(String url) async {
    final uri = Uri.parse(url);
    if (await canLaunchUrl(uri)) {
      await launchUrl(uri);
    } else {
      throw 'Could not launch $url';
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("Empresas Famosas onde passou"),
        backgroundColor: Color(0xff000000),
      ),
      body: ListView(
        children: companies.map((company) {
          return CompanyCard(
            company: company,
            onTap: () => _launchURL(company.websiteUrl),
          );
        }).toList(),
      ),
    );
  }
}

class Company {
  final String name;
  final String description;
  final String logoUrl;
  final String websiteUrl;

  Company({
    required this.name,
    required this.description,
    required this.logoUrl,
    required this.websiteUrl,
  });
}

class CompanyCard extends StatelessWidget {
  final Company company;
  final VoidCallback onTap;

  const CompanyCard({
    Key? key,
    required this.company,
    required this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Card(
        margin: EdgeInsets.all(16),
        child: Column(
          children: [
            Image.network(company.logoUrl),
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: Text(
                company.description,
                textAlign: TextAlign.center,
                style: TextStyle(fontSize: 16),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

```

***
**Esta tela é uma forma interativa de explorar as empresas com as quais Hans Zimmer trabalhou, exibindo informações detalhadas sobre cada uma e permitindo que o usuário acesse diretamente os sites das empresas. A funcionalidade de abrir links é feita de forma simples e eficiente utilizando o pacote url_launcher.**

## Tela Musicas
``` Dart 
import 'package:flutter/material.dart';
import 'package:audioplayers/audioplayers.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: MusicasScreen(),
    );
  }
}

// Classe Musica para armazenar as informações de cada música
class Musica {
  final String titulo;
  final String url;

  Musica({required this.titulo, required this.url});
}

// Classe para a tela de músicas
class MusicasScreen extends StatefulWidget {
  @override
  _MusicasScreenState createState() => _MusicasScreenState();
}

class _MusicasScreenState extends State<MusicasScreen> {
  final AudioPlayer _audioPlayer = AudioPlayer();

  final List<Musica> musicas = [
    Musica(
      titulo: 'Batman: Cavaleiro das Trevas',
      url:
          'https://www.dropbox.com/scl/fi/s1b77sh3hsm1or565hdwp/The-Dark-Knight-Rises-OST-1.-A-Storm-is-Coming-Hans-Zimmer-M4A_128K.m4a?rlkey=77s9iv9m3yo337dzhtyp06eol&st=j2fhlrex&raw=1',
    ),
    Musica(
      titulo: 'Rango',
      url:
          'https://www.dropbox.com/scl/fi/bjwndvqz84xxmq47gm4m3/Rango-Suite-M4A_128K.m4a?rlkey=x9ybw55p4fl7wh5e1qo1xlj9c&st=8qyn3stu&raw=1',
    ),
    Musica(
      titulo: 'Os Simpsons',
      url:
          'https://www.dropbox.com/scl/fi/y8p8fw4pii2ldlud2cypx/The-Simpsons-Movie-OST-_1-The-Simpsons_-television-theme-M4A_128K.m4a?rlkey=fpmurc11i5x6e42oi166ztajy&st=4wmqeim8&raw=1',
    ),
    Musica(
      titulo: 'Piratas do Caribe: No Fim do Mundo',
      url:
          'https://www.dropbox.com/scl/fi/6r3paucwx0t2xycq6kmks/Up-Is-Down-From-_Pirates-of-the-Caribbean_-At-World_s-End__Score-M4A_128K.m4a?rlkey=whxnu6bsjrfbg547h8js33cw3&st=lp1e9jdy&raw=1',
    ),
    Musica(
      titulo: 'Piratas do Caribe: O Baú da Morte',
      url:
          'https://www.dropbox.com/scl/fi/pupw3gk94wxazgeg2865h/Pirates-Of-The-Caribbean-Dead-Man_s-Chest-Score-01-Jack-Sparrow-Hans-Zimmer-M4A_128K.m4a?rlkey=fcr6zrr3apjcl6bo9fm69gfrb&st=yzq779pz&raw=1',
    ),
    Musica(
      titulo: 'Batman Begins',
      url:
          'https://www.dropbox.com/scl/fi/hcr3mbtebkhtguvg6ti2n/Batman-Begins-OST-Vespertilio-M4A_128K.m4a?rlkey=3hxn66meiisoaswgo814iqwrm&st=n6tyetqm&raw=1',
    ),
    Musica(
      titulo: 'INTERSTELLAR',
      url:
          'https://www.dropbox.com/scl/fi/6py143gvu0v5rzftt4f9y/Interstellar-Main-Theme-Extra-Extended-Soundtrack-by-Hans-Zimmer-M4A_128K.m4a?rlkey=lnj59atndcng7a3ftjwr0gnvv&st=fivu0k53&raw=1',
    ),
    Musica(
      titulo: 'PIRATAS DO CARIBE - Trilha Principal',
      url:
          'https://www.dropbox.com/scl/fi/dh67b8j9zwghbg1iu5r6s/Main-Theme-_-Pirates-of-the-Caribbean-M4A_128K.m4a?rlkey=4tl8fs3w1ri7u7f1mfllwvxgn&st=w8jvffqw&raw=1',
    ),
    Musica(
      titulo: 'O Chamado',
      url:
          'https://www.dropbox.com/scl/fi/zqfgrnbpebn9hb3wpq0cz/O-Chamado-Trailer-Original-M4A_128K.m4a?rlkey=p5vv98i0s581mv4i6vsu1e2q6&st=jvpblf10&raw=1',
    ),
    Musica(
      titulo: 'Pear Harbor',
      url:
          'https://www.dropbox.com/scl/fi/e5rqwnperh5ef86s77zw2/Pearl-Harbor-Soundtrack-Tennessee-Hans-Zimmer-M4A_128K.m4a?rlkey=dpknna3qajb8h3i7euuuje73h&st=jn70j025&raw=1',
    ),
    Musica(
      titulo: 'Gladiador',
      url:
          'https://www.dropbox.com/scl/fi/u60x8cumw6llxf31nw0wh/Gladiator-Now-We-Are-Free-Super-Theme-Song-M4A_128K.m4a?rlkey=86eap58fzhqirmp1sw79ztnth&st=w8zg1wb5&raw=1',
    ),
    Musica(
      titulo: 'Rei Leão',
      url:
          'https://www.dropbox.com/scl/fi/nucosvdhdyl2pd3iendwi/Lion-King-Complete-Score-01-Circle-Of-Life-Hans-Zimmer-M4A_128K.m4a?rlkey=ec6dg1okw0u1zmxp3n7yooys6&st=43c2alw7&raw=1',
    ),
  ];

  // Função para reproduzir a música
  void _playMusic(String url) async {
    await _audioPlayer.stop(); // Parar qualquer áudio em execução
    await _audioPlayer.play(url); // Reproduzir diretamente com o URL
  }

  @override
  void dispose() {
    _audioPlayer.dispose(); // Liberar recursos do player ao sair
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Músicas'),
        backgroundColor: Colors.black,
      ),
      body: Stack(
        fit: StackFit.expand,
        children: [
          // Imagem de fundo
          Image.network(
            'https://www.dropbox.com/scl/fi/gtk4upktuoe3a4ndujt3a/92d5b2f4-4b69-4d87-8614-4014132ef204.jpg?rlkey=5lvrye0zhc5itxoy37n7nq3vj&st=rvt596og&raw=1',
            fit: BoxFit.cover,
          ),
          Container(
            color: Colors.black.withOpacity(0.6), // Camada escurecida
          ),
          ListView.builder(
            itemCount: musicas.length,
            itemBuilder: (context, index) {
              final musica = musicas[index];
              return ListTile(
                leading: Icon(
                  Icons.music_note,
                  color: Colors.white,
                  size: 40,
                ),
                title: Text(
                  musica.titulo,
                  style: TextStyle(color: Colors.white, fontSize: 18),
                ),
                trailing: Icon(
                  Icons.play_arrow,
                  color: Colors.white,
                ),
                onTap: () {
                  _playMusic(musica.url); // Reproduzir a música ao clicar
                },
              );
            },
          ),
        ],
      ),
    );
  }
}

```

***
**A tela MusicasScreen oferece uma interface para listar várias músicas de Hans Zimmer, com a funcionalidade de tocar cada uma delas ao ser clicada. O design utiliza uma imagem de fundo com uma camada escurecida para destacar os itens da lista. O uso do AudioPlayer permite a reprodução do áudio de cada faixa a partir de um link remoto (no caso, Dropbox), e o app é responsivo ao comportamento do usuário ao selecionar músicas.**


## Pubspec
``` Dart
dependencies:
  flutter:
    sdk: flutter
  flutter_native_splash: ^2.0.5
  audioplayers: ^0.20.1
  url_launcher: ^6.0.20
 
flutter_native_splash:
  color: "#ffffff"
  android: true
  ios: true
```

***
- **flutter_native_splash: Adiciona uma tela de carregamento (splash screen) personalizada que aparece enquanto o app está carregando. A tela de splash terá a cor de fundo branca em ambos Android e iOS.**

- **audioplayers: Permite reproduzir áudio (como músicas) dentro do seu aplicativo a partir de URLs ou arquivos locais.**

- **url_launcher: Permite abrir URLs, como sites ou links de aplicativos externos, diretamente do seu app.**


# Video app


https://github.com/user-attachments/assets/c8df9b1d-34df-4ab7-ad0f-64643bcaeba0

