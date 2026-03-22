# Flappy Bird com IA usando NEAT

## Visão geral
Este projeto implementa um jogo no estilo **Flappy Bird** com duas possibilidades de execução:

- **modo manual**, em que o jogador controla o pássaro pelo teclado;
- **modo IA**, em que uma rede neural evolutiva toma as decisões automaticamente.

A inteligência artificial foi construída com a biblioteca **NEAT-Python**. O método utilizado é o **NEAT (NeuroEvolution of Augmenting Topologies)**, uma técnica de evolução de redes neurais que ajusta pesos, conexões e, ao longo do processo, pode evoluir a própria estrutura da rede.

---

## Onde o método NEAT aparece no código

O uso do método NEAT no projeto acontece principalmente nestes pontos:

### 1. Importação da biblioteca
O projeto importa a biblioteca `neat`, que será usada para configuração, população, redes neurais e evolução:

```python
import neat
```

### 2. Criação das redes neurais de cada indivíduo
Dentro da função `main(genomes, config)`, o código percorre os genomas da geração atual e cria uma rede neural para cada um:

```python
for _, genome in genomes:
    rede = neat.nn.FeedForwardNetwork.create(genome, config)
    redes.append(rede)
    genome.fitness = 0
    listGenomes.append(genome)
    birds.append(Bird(230,350))
```

Aqui acontece a ligação entre:

- **genoma**: representação evolutiva do indivíduo;
- **rede neural**: estrutura usada para decidir quando o pássaro deve pular;
- **bird**: agente do jogo controlado por essa rede.

### 3. Leitura do arquivo de configuração do NEAT
A configuração evolutiva é carregada na função `run(pathConfig)`:

```python
config = neat.config.Config(
    neat.DefaultGenome,
    neat.DefaultReproduction,
    neat.DefaultSpeciesSet,
    neat.DefaultStagnation,
    pathConfig
)
```

Essa etapa define os parâmetros da evolução, como:

- quantidade de entradas e saídas da rede;
- taxa de mutação;
- regras de reprodução;
- especiação;
- estagnação.

### 4. Criação da população evolutiva
A população representa o conjunto de indivíduos que serão avaliados e evoluídos a cada geração:

```python
populacao = neat.Population(config)
```

> Observação: em versões atuais do `neat-python`, o correto é `neat.Population(config)`.

### 5. Execução do processo evolutivo
A evolução da IA acontece quando a população executa a função de fitness:

```python
populacao.run(main, 50)
```

Isso significa que:

- a função `main` é usada como **função de avaliação**;
- o algoritmo evolui os indivíduos por até **50 gerações**;
- em cada geração, os pássaros são testados no jogo e recebem fitness conforme seu desempenho.

---

## Onde a IA é usada no jogo

A IA aparece na lógica que decide as ações do pássaro durante a partida.

### 1. Ativação do modo IA
O projeto usa a variável:

```python
aiPlaying = True
```

Quando ela está ativada, o jogo entra em modo de treinamento/execução automática.

### 2. Controle dos pássaros pela rede neural
Durante o loop principal, cada pássaro controlado pela IA recebe informações do cenário e a rede retorna uma saída:

```python
output = redes[i].activate((bird.y,
                            abs(bird.y - pipes[indicePipe].height),
                            abs(bird.y - pipes[indicePipe].posBottom)))
```

As entradas da IA são:

1. `bird.y` → posição vertical do pássaro;
2. `abs(bird.y - pipes[indicePipe].height)` → distância até o topo da abertura do cano;
3. `abs(bird.y - pipes[indicePipe].posBottom)` → distância até a parte inferior da abertura.

Essas três entradas permitem que a rede “observe” o estado atual do jogo.

### 3. Decisão de pular
Depois da ativação da rede, a saída é testada:

```python
if output[0] > 0.5:
    bird.jump()
```

Ou seja:

- se a saída da rede for maior que `0.5`, o pássaro pula;
- caso contrário, ele continua em queda/movimento.

Esse é o ponto central da inteligência artificial no projeto: a rede neural decide a ação com base nas informações do cenário.

---

## Como o fitness da IA é calculado

A IA aprende por meio de **fitness**, que é uma pontuação de desempenho para cada genoma.

### 1. Recompensa por permanecer vivo
A cada ciclo do jogo, o pássaro recebe um pequeno aumento de fitness:

```python
listGenomes[i].fitness += 0.1
```

Isso incentiva os indivíduos a sobreviverem mais tempo.

### 2. Penalidade por colisão
Quando o pássaro bate em um cano, ele perde fitness:

```python
listGenomes[i].fitness -= 1
```

Isso desestimula comportamentos ruins.

### 3. Recompensa por passar pelos canos
Quando um cano é ultrapassado, os genomas restantes recebem bônus:

```python
for genome in listGenomes:
    genome.fitness += 5
```

Esse é o principal reforço positivo do projeto, pois premia redes que conseguem avançar no jogo.

---

## Papel da função `main(genomes, config)`

No modo IA, a função `main` deixa de ser apenas a função principal do jogo e passa a atuar também como **função de fitness do NEAT**.

Ela é responsável por:

- criar os pássaros de cada genoma;
- criar as redes neurais associadas;
- executar o jogo em tempo real;
- medir o desempenho de cada indivíduo;
- ajustar o fitness durante a simulação.

Em outras palavras, o jogo serve como **ambiente de avaliação** da inteligência artificial.

---

## Exibição da geração na tela

Quando o modo IA está ativo, a geração atual é mostrada no HUD:

```python
if aiPlaying:
    text = pointsFonts.render(f"Geração: {geracao}", 1, (255, 255, 255))
    screen.blit(text, (10, 10))
```

Isso é útil para acompanhar visualmente o progresso do treinamento.

---

## Fluxo resumido da IA no projeto

1. O arquivo `config.txt` define as regras evolutivas do NEAT.
2. A função `run(pathConfig)` cria a configuração e a população.
3. A população chama `main(genomes, config)` para avaliar cada geração.
4. Cada genoma gera uma rede neural.
5. Cada rede controla um pássaro.
6. O jogo fornece entradas para a rede.
7. A rede decide se o pássaro deve pular.
8. O fitness é ajustado conforme sobrevivência, colisões e pontuação.
9. O NEAT cria novas gerações com base nos melhores indivíduos.

---

## Tecnologias utilizadas

- **Python 3**
- **Pygame** para renderização e loop do jogo
- **NEAT-Python** para evolução das redes neurais
- **Programação orientada a objetos** para modelagem de pássaro, cano e chão

---

## Observações técnicas

Há um ponto no código que merece atenção:

```python
populacao = neat.population(config)
```

Em versões atuais da biblioteca, o correto é:

```python
populacao = neat.Population(config)
```

Se permanecer em minúsculo, ocorrerá o erro:

```python
TypeError: 'module' object is not callable
```

---

## Conclusão

Este projeto usa IA com NEAT para ensinar um pássaro virtual a jogar Flappy Bird de forma autônoma. A inteligência surge da evolução sucessiva dos genomas, que são transformados em redes neurais e avaliados no ambiente do jogo. Quanto melhor a rede joga, maior seu fitness e maior a chance de influenciar as próximas gerações.
