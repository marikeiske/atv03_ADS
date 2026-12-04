# Streamlit Applications — ADS Coursework

Three independent Python applications under `python/`: `analisador.py` analyzes text and word frequencies; `calculadora.py` calculates right-triangle dimensions and angles and plots a triangle with Matplotlib; `loteria.py` demonstrates random sampling and set intersection in an offline simulation.

Install streamlit and matplotlib in a Python environment, then run each separately with `streamlit run python/analisador.py` (or substitute the other filename). Review empty token handling, Unicode character counts, angle conventions and duplicate-number validation. No prediction or betting service is provided. Preserve original course credits.

## Previous documentation

# Olá, tudo bem? Meu nome é Mariana Keiske, e desenvolvi estas três atividades utilizando a biblioteca Streamlit 📔

# ATV 01 💡
Calculadora Trigonométrica em Python

* Objetivo: Criar um aplicativo em Python que utilize as funções trigonométricas da biblioteca math para calcular distâncias e ângulos em um triângulo retângulo.

Entrada do usuário:
O usuário deve ser capaz de inserir o comprimento de dois lados de um triângulo retângulo ou o comprimento de um lado e um ângulo (em graus).

1)  Cálculo de distâncias:
Se o usuário inserir o comprimento de dois lados, o aplicativo deve calcular o comprimento do terceiro lado usando o Teorema de Pitágoras e as funções trigonométricas.

2) Cálculo de ângulos:
Se o usuário inserir o comprimento de um lado e um ângulo, o aplicativo deve calcular os outros dois ângulos e o comprimento dos outros dois lados usando as funções trigonométricas.

3) Saída:
O aplicativo deve exibir os resultados dos cálculos, incluindo o comprimento dos três lados e os três ângulos (em graus).


# ATV 02 💡
Simulador de Loteria em Python

bjetivo: Criar um aplicativo em Python que simule um jogo de loteria, utilizando as funções da biblioteca random para gerar números aleatórios e exibir os resultados.

Funcionalidades:

1- Escolha do tipo de loteria:
- O usuário deve ser capaz de escolher entre diferentes tipos de loteria, como Mega Sena, Quina, Lotofácil, etc.
- Cada tipo de loteria terá um intervalo de números e uma quantidade de números a serem sorteados diferentes.

2- Geração de números aleatórios:
- O aplicativo deve gerar a quantidade de números aleatórios definida pelo tipo de loteria, sem repetições, dentro do intervalo permitido.
- Utilize as funções random.sample() ou random.shuffle() para gerar os números sem repetição.

3- Entrada do usuário:
- Permitir que o usuário insira seus próprios números da sorte, validando se a quantidade e o intervalo estão corretos para o tipo de loteria escolhido.

4- Comparação dos números
- Comparar os números gerados pelo aplicativo com os números informados pelo usuário.
- Exibir quantos números o usuário acertou.

5- Saída:
 - Exibir os números sorteados pelo aplicativo.
- Exibir os números informados pelo usuário.
- Exibir a quantidade de acertos.
- Parabenizar o usuário caso ele acerte todos os números.



# ATV 03 💡
Analisador de Texto em Python

bjetivo: Criar um aplicativo em Python que utiliza funções de manipulação de strings para analisar um texto fornecido pelo usuário.

Funcionalidades:

1-Entrada do usuário:
- O usuário deve fornecer um texto de entrada, que pode ser digitado diretamente ou lido de um arquivo

2-Análise do texto:
- Contar o número de palavras no texto.
- Contar o número de frases no texto.
- Calcular a frequência de cada palavra no texto.
- Encontrar a palavra mais frequente no texto.
- Identificar e contar os diferentes tipos de caracteres no texto (letras, números, pontuação, etc.).

3-Saída:
- Exibir as estatísticas do texto, como número de palavras, frases e frequência de palavras.
- Mostrar a palavra mais frequente e sua contagem.
- Apresentar a contagem de cada tipo de caractere.
