## A interface

A interface da _Unity_ é um pouco confusa na primeira vez que você a observa, portanto tentaremos clarificar ela nessa seção. Porém, para conhecimentos mais aprofundados sobre, recomendamos o [_Unity Learn_](https://learn.unity.com)

### A interface geral

![Interface da Unity](https://github.com/Antonio-Secchin/Risk-of-Survivors/blob/ReadMeChanges/Imagens/Unity_Geral.png)

A imagem acima mostra um geral da interface da Unity. Como pode-se observar há opções padrões de aplicativo, como o "file", que possuí opções para salvar o arquivo, e o "edit". A "scene" é a tela que demonstra o cenário, ela possuí opções de mover, mudar de tamanho objetos, também pode mudar o tipo de visão de 2D para 3D, não recomendamos que faça isso, pois o jogo foi desenvolvido em 2D. Agora, explicaremos mais sobre outros elementos da tela.

### Área do projeto

![Área do Projeto](https://github.com/Antonio-Secchin/Risk-of-Survivors/blob/ReadMeChanges/Imagens/Unity_Project.png)

Nesta área é onde se encontra todas as pastas do projeto e todos os arquivos, sendo a melhor maneira de se navegar entre eles. Destaca-se uma pasta em especial na imagem acima, a pasta "_Scripts_", na qual se encontra os códigos do jogo, escritos em C#

### Hierarchy

![Hierarquia da Unity](https://github.com/Antonio-Secchin/Risk-of-Survivors/blob/ReadMeChanges/Imagens/Unity_Hier.png)

A hierarchy é onde nosso cenário e os objetos que ele possuí se encontram. Portanto, é possível visualizar todos os elementos que foram utilizados para produzir um cenário específico e também pode utilizar dessa aba para navegar nele.

### Inspector

![Inspetor da Unity](https://github.com/Antonio-Secchin/Risk-of-Survivors/blob/ReadMeChanges/Imagens/Unity_Inspec.png)

O inspector é uma interface vital para o desenvolvimento do jogo. É nele que podemos observar e ajustar diversas características dos nossos itens da hierarchy, como por exemplo, as coordenadas de um objeto no cenário, o valor da velocidade de um personagem, que componentes o objeto possuí (corpo rígido, detector de colisões, entre outros). E além de observar, podemos adicionar esses componentes caso seja necessário.


### Botão de Play

![Botão de jogar](https://github.com/Antonio-Secchin/Risk-of-Survivors/blob/ReadMeChanges/Imagens/Unity_Play.png)

Na imagem acima, observa-se três botões, o mais importante para nós no momento é o primeiro, este botão simula seu cenário para que você possa ter a experiência de como está a gameplay dele. Permitindo analisar o movimento do personagem, a velocidade dos inimigos, as interações com o mapa, entre diversas outros aspectos.    
Para sair desse modo é só pressionar o botão novamente.

## O Código

Nesta seção iremos explicar conhecimentos básicos para o entendimento dos códigos do jogo. Abordando assuntos como: Funções e classes principais.    
Para mais informações, recomendamos acessar o [manual da _Unity_](https://docs.unity3d.com/Manual/)

### Funções principais

    Start()

Esta função é chamada antes da atualização do primeiro frame, utilizamos no nosso código normalmente para inicializar alguns parâmetros como o RigidBody.

    Update()

Esta função é chamada uma vez por frame, utilizamos ela frequentemente para fazer operações que precisam ser executadas frequentemente.

    LateUpdate()

Esta função é chamada logo após a Update acabar, então ela se torna excelente para operações como o controle da câmera do personagem, já que a posição dele é atualizada na função anterior. Esta também é invocada uma vez por frame.

    FixedUpdate()

A FixedUpdate normalmente é chamada mais frequentemente do que a Update, podendo ser chamada várias vezes por frame. Um diferencial dela é que ela é invocada em um intervalo fixo de tempo.


### Classes

    Animator

O animator é a classe que controla as animações dos personagens, então utilizamos ele normalmente para fazer a transição entre elas.

    LayerMask

A LayerMask normalmente é utilizada no nosso código como referência ao chão do nosso cenário, portanto é essencial em funções como IsGrounded para verificar se o objeto está no ar ou não.

    Rigidbody2D

O Rigidbody2D é o corpo rígido do objeto ao qual essa variável está atribuída, podemos usar ele para várias coisas, como por exemplo adicionar velocidade a ele para fazê-lo mover.

    Transform

Transform é uma classe na qual fica armazenada os atributos de posição, rotação e escala de um objeto, e possuí funções para interagir com eles.

    Vector2

Como o nome indica é uma classe que representa um vetor de duas dimensões, com operações relacionadas a ele.