# Introdução
Nesse projeto, utilizamos um arquivo json contendo informações de filmes de ficção científicas, e nós as exibimos através de uma ListView.
<br>
# Arquivo json e estruturação da classe
Incluímos o arquivo json na pasta assets.
<br>
O arquivo json está estruturado no seguinte formato:
```
"title": "The Thing",
"description": "An Antarctic research team encounters a shape-shifting alien that can imitate any creature, leading to paranoia and terror.",
"genre": "Horror",
"director": "John Carpenter",
"poster": "https://image.tmdb.org/t/p/original/a9RjXOIIB56k2rGoL3Fk3nRHHHQ.jpg"
```
Para cada instância de filme nesse arquivo, ele possui cinco características:
<br>
* title: O título do filme
* description: Uma breve descrição do filme
* genre: O gênero desse filme, além do de ficção científica
* director: O nome do diretor do filme
* poster: O link da imagem do poster do filme
<br>

Para podermos instanciar esses itens da lista de filmes, precisamos criar uma classe que possui atributos de acordo com as características de cada item da lista. 
<br>
Criamos o arquivo Filme.dart para esta função:
```
class Filme {
late String nome;
late String descricao;
late String poster;
late String diretor;
late String genero;
Filme()
{
nome = '';
descricao = '';
poster = '';
diretor = '';
genero = '';
}
```
Cada atributo representa uma característica da classe:
* nome = title
* descricao = description
* genero = genre
* diretor = director
* poster = poster
<br>
Criamos o método construtor:

```
Filme.v(this.nome, this.descricao, this.poster, this.diretor, this.genero,);
```
<br>
Depois disso utilizamos a função fromjson() para fazer um Map indicando o atributo (do tipo String) e o seu valor (do tipo Dynamic):

```
Filme.fromjson(Map<String, dynamic> json)
  : nome = json['title'] as String,
  descricao = json['description'] as String,
  poster = json['poster'] as String,
  genero = json['genre'] as String,
  diretor = json['director'] as String;
```
# Exibindo dados
Para coletar os dados do arquivo json, criamos um estado onde teremos uma lista de objetos e um método que leia o arquivo json. Depois chamamos a função fromjson da nossa classe e atribuímos à lista de objetos os valores corretos de cada filme. E atribuímos a variável do total ao tamanho da lista:

```
class MainAPP extends State<MainApp> {
  List<Filme> filmes = List.empty();
  int total = 0;
  Future<void> readJson() async {
    final String response = await rootBundle.loadString('assets/movies.json');
    Iterable data = await json.decode(response);
    filmes = List<Filme>.from(data.map((model) => Filme.fromjson(model)));
    total = filmes.length;
    setState(() {
      filmes;
      total;
    });
  }
```
<br>
Depois chamamos o método e iniciamos o estado:

```
  @override
  initState() {
    super.initState();
    readJson();
  }
```
E por último, exibimos a lista de objetos através dos widgets e de uma ListView baseada na nossa lista de objetos. Sendo cada objeto identificado pela lista, seu índice e seu atributo a ser exibido (filmes[index].atributo):

```
@override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body:  Center(
                child: Column(
          children: <Widget>[
            Text('Nesse arquivo temos $total filmes'),
            Expanded(
            child: ListView.builder(
              itemCount: filmes.length,
              shrinkWrap: true,
              scrollDirection: Axis.vertical,
              padding: const EdgeInsets.all(20),
              itemBuilder: (BuildContext context, int index) {
                return Card(
                  color: Colors.lightBlue,
                    child: Padding(
                      padding: const EdgeInsets.all(20),
                      child: Column(
                        children: <Widget>[
                          Text(
                            filmes[index].nome,
                          ),
                          Text(filmes[index].descricao),
                          Text(filmes[index].genero),
                          Text(filmes[index].diretor),
                          Image(image: NetworkImage(filmes[index].poster)),
                        ],
                      ),
                    ),
                  );
              },
            ),
            )
          ],
        ))),
      );  
  }
}
```


