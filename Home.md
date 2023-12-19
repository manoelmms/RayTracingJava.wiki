# Introdução

Desde os anos 80, O Path Tracing é uma técnica bastante conhecida na Computação Gráfica que possui como intuito simular o comportamento de um raio de luz em uma cena e seus objetos. Essa técnica possui como principal aplicação criar imagens ou animações extremamente realistas, mas sua execução é extremamente lenta, principalmente na época de sua concepção. Com o avanço do poder computacional, já nos anos 90 haviam aplicações capazes de reproduzir um algoritmo baseado em Path Tracing em computadores pessoais, como o _Bryce 3D_.

<p align="center">
<img width="700" alt="Captura de Tela 2023-12-18 às 22 18 35" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/8b73edcf-c0f3-4bf2-9e70-3453baf0ceae">
</p>

Porém, tal técnica se mostrou bastante popular em animações 3D, através da Pixar - pioneira na área e que usaremos um algoritmo otimizado por eles, mas ainda não era possível reproduzir em tempo real. Até a NVIDIA conseguir esse feito com um algoritmo menos custoso, o Ray Tracing, e otimizado para sua arquitetura CUDA.

<p align="center">
<img width="700" alt="Captura de Tela 2023-12-18 às 22 18 35" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/a1086e68-b91c-4279-be98-3a53ca578154">
</p>

# Ray Tracing vs Path Tracing

A diferença entre Ray Tracing e Path Tracing é bem tênue, muitos autores consideram o Path Tracing apenas uma versão aprimorada do Ray Tracing, isso se deve por conta das diferentes formas de se resolver o mesmo problema: Como simular a luz?

O Ray tracing ocorre quando raios que se dirigem para câmera (ou visão) atingem um objeto. Múltiplos raios são então projetados a partir desse ponto de origem em direção às várias fontes de luz. Esses raios podem interagir com outros objetos ou alcançar suas fontes de luz, dependendo de onde pousam. As informações são coletadas e calculadas para o ponto original do raio, e essas informações geram a imagem. Isso simula de certa forma o que a luz realmente faz.

Já o Path Tracing ocorre quando o raio atinge um objeto e depois reflete para tentar alcançar uma fonte de luz. Ele fará isso tantas vezes quantas forem necessárias até alcançar a fonte de luz. Isso é como a luz realmente se comporta; cada cálculo de reflexão fornece mais dados e, além disso, o tamanho e a forma real da fonte de luz também são relevantes. Isso representa uma simulação real da luz.

Por isso, o Path Tracing é mais realista e mais custoso. Jogos com RTX geralmente implementam o Ray Tracing, ou um Híbrido com o Path Tracing. Atualmente apenas animações e renderizadores que não são em tempo real usam o Path Tracing de forma integral (Por curiosidade, apenas alguns jogos possuem somente Path Tracing, como o Quake II RTX)

# O Projeto

## Implementando Path Tracing

Podemos implementar o Path Tracing como um algoritmo recursivo simples baseado no Monte Carlo. Para calcular a cor de um pixel de imagem, diversos raios são rastreados a partir do ponto de vista através desse pixel, de forma randômica. Quando um raio intersecta uma superfície, a iluminação direta das fontes de luz é calculada para o ponto de interseção (o que inclui o rastreamento de raios de sombra entre as fontes de luz e o ponto de interseção).

Além disso, um novo raio é gerado para calcular a iluminação indireta. A direção do novo raio é escolhida estocasticamente com base nas propriedades de espalhamento de luz do material da superfície: especular ou opaco, reflexivo ou refrativo. Quando tal raio atinge outra superfície, a iluminação direta é calculada lá (incluindo o rastreamento de mais raios de sombra), um novo raio é gerado e assim por diante. As cores de todos os raios em todas as profundidades contribuem para a cor do pixel do raio de origem. A recursão para quando o novo raio não atinge uma superfície, ou quando uma profundidade máxima de recursão predefinida é alcançada.

<p align="center">
<img width="700" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/518a223c-2720-4002-b646-de83f345efe0">
</p>

O que gera a seguinte imagem:

<p align="center">
<img width="700" alt="Captura de Tela 2023-12-18 às 23 51 15" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/4f6f5b0f-4e8f-4603-ab74-8deba2eea398">
</p>

A Figura mostra imagens renderizadas com Path Tracing com 1, 16 e 256 amostras por pixel na cena da caixa apresentada. A imagem à esquerda foi renderizada rapidamente, mas possui muito ruído, gerado pelo término abrupto da recursão ou pelo não encontro do raio na superfície; as outras imagens levaram mais tempo para serem renderizadas, mas têm muito menos ruído. Apesar do ruído, um artista pode formar uma opinião sobre a iluminação e os materiais na cena mesmo com apenas algumas amostras por pixel, ou seja, após algumas iterações em uma sessão interativa.

## O Raio de Luz

Para calcular o raio, usaremos uma **interpolação linear**, em que um raio R tem a função $𝐏(𝑡)=𝐀+𝑡𝐛$, no qual 𝐀 é a origem o raio e 𝐛 é a direção, assim teremos como saber como o raio de luz se move em um espaço 3D, através de uma câmera (viewport).

<p align="center">
<img width="700" alt="Captura de Tela 2023-12-18 às 23 51 15" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/90dd9cf5-900a-4cee-90c9-e67d631d1859">
</p>

## Objetos
Para que o projeto funcione, precisamos de alguns objetos para renderizar, para isso vamos implementar as formas geométricas essenciais: Esfera, Quadriláteros e Triângulos. Eles serão armazenados em uma lista chamada *HitList* em que o raio irá fazer uma varredura para saber se acertou algum elemento.

### Esfera
Para qualquer objeto, para desenhá-lo na imagem basta apenas um raio o acertar. Assim, devemos encontrar uma forma de calcular como o nosso raio intercepta uma esfera.

### Quadriláteros e Triângulos

## Materiais

## Texturas

### Ruído de Perlin

## Modelos 3D

## Otimizações
Com o algoritmo finalizado, é perceptível o quão lento é com cenários muito complexos. Assim, para termos um tempo razoável para renderizar, vamos atacar na maior lentidão: A checagem se um objeto foi realmente acertado por um raio.

### AABB e BVH
O algoritmo AABB 

### Multithreading

# Resultados

<p align="center">
<img width="1280" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/de48f00d-7525-4ff5-addc-9d62b06da5cd">
<img width="1280" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/6c7eb4a7-1bb6-4931-9337-b1cdb67c25c2">
<img width="1280" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/346b260c-521b-4e0e-95c1-83211f2f20db">
<img width="1080" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/6e4704e1-683f-4f7c-9574-6cf191c3dad3">
<img width="1280" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/96de31d1-91ee-4e89-8b42-2c9b1b4f62ac">
<img width="1280" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/dfa79317-97d9-4044-9082-cb6786ceb730">
<img width="1080" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/e48f3c3e-d7c0-42d9-a100-06dd253cf8e2">
<img width="1080" alt="Captura de Tela 2023-12-18 às 23 47 05" src="https://github.com/manoelmms/RayTracingJava/assets/69607669/1fa5a13f-4dbe-429a-960d-5000b4e6e44b">
</p>






