
# Álgebra Linear em Python

Repositório didático com exemplos executáveis, exercícios e notas sobre Álgebra Linear implementados principalmente com NumPy. O material percorre desde escalares, vetores, matrizes e sistemas lineares até transformações, decomposições matriciais, visualização de dados e exemplos de aprendizado de máquina.

O projeto reúne estudos independentes que conectam conceitos matemáticos a implementações computacionais com Python.

## Índice

- [Objetivo](#objetivo)
- [Stack Tecnológica](#stack-tecnológica)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Principais Implementações](#principais-implementações)
- [Conhecimentos Técnicos Aplicados](#conhecimentos-técnicos-aplicados)
- [Arquitetura e Fluxo de Execução](#arquitetura-e-fluxo-de-execução)
- [Como Executar o Projeto](#como-executar-o-projeto)
- [Testes e Validações](#testes-e-validações)
- [Considerações Finais](#considerações-finais)

## Objetivo

O projeto busca conectar conceitos matemáticos a implementações computacionais com Python.

Os exemplos demonstram:

- Representação de escalares, vetores, matrizes e tensores.
- Operações vetoriais e matriciais.
- Sistemas lineares e eliminação gaussiana.
- Normas, determinantes, inversas e pseudoinversas.
- Transformações geométricas.
- Autovalores, autovetores e decomposições matriciais.
- Redução de dimensionalidade com PCA.
- Representação e preparação de dados.
- Aplicações introdutórias de aprendizado de máquina.

O conteúdo está organizado por temas, reunindo conceitos fundamentais, exercícios acadêmicos e aplicações práticas.

## Stack Tecnológica

| Tecnologia | Utilização no projeto |
|---|---|
| Python | Implementação dos exemplos e exercícios |
| NumPy | Arrays, álgebra linear, sistemas, normas, decomposições e operações numéricas |
| Matplotlib | Visualização de vetores, retas e transformações |
| SciPy | Verificação de matrizes simétricas |
| scikit-learn | PCA, Linear Regression, Lasso, Ridge e LinearSVC |
| pandas | Criação e manipulação de DataFrames |
| seaborn | Visualização de dados Iris por pair plots |
| Plotly | Visualização tridimensional de vetores |
| TensorFlow | Conversão de tensores e construção de uma rede sequencial simples |
| PyTorch | Conversão de arrays NumPy para tensores PyTorch |
| sentence-transformers | Geração de embeddings de textos |
| ucimlrepo | Consulta de dados externos da UCI |
| openpyxl | Leitura de arquivos Excel |

## Estrutura do Projeto

~~~text
.
├── Aplicações/
│   ├── pca.py
│   ├── rede_neurais.py
│   └── sistemas_lineares.py
├── Conceitos_iniciais/
│   ├── Exercicios/
│   │   ├── Ex001/
│   │   ├── Ex002/
│   │   ├── Ex003/
│   │   ├── Ex004/
│   │   └── Ex_representacao_dados/
│   ├── Revisao/
│   │   ├── escalar_vetor_matriz_tensor.py
│   │   ├── sistema_linear.py
│   │   └── imagens dos gráficos
│   ├── definição.txt
│   ├── inicio.py
│   ├── representação_dados.py
│   ├── sistema_linear.py
│   └── imagens dos gráficos
├── Faculdade/
│   ├── Matrizes/
│   └── SistemasLineares/
├── Matrizes/
├── Operação/
├── Preve_Preco_pizza/
│   ├── main.py
│   └── planilha.xlsx
├── Transformação/
│   ├── Desafio/
│   ├── eigendecomposition.py
│   ├── eigenvector_eigenvalues.py
│   ├── matriz_cisalhamento_rotacao.py
│   ├── matriz_determinante.py
│   ├── matriz_espelhamento_escalonamento.py
│   ├── matriz_inversa_sistemaLinear.py
│   ├── plotagem.py
│   ├── principal_component_analysis.py
│   ├── pseudoinversa.py
│   ├── singular.py
│   └── transformacao.txt
├── Vetores/
├── adivinha_animal.py
├── .gitattributes
├── .gitignore
└── README.md
~~~

## Principais Implementações

### Operações vetoriais e matriciais

Os diretórios `Vetores`, `Matrizes` e `Operação` demonstram arrays NumPy utilizados como representações computacionais de conceitos matemáticos.

São utilizados:

- Broadcasting de escalares.
- Operações elemento a elemento.
- Soma por eixo.
- Multiplicação por `@` ou `np.matmul`.
- Produto escalar por `np.dot`.
- Transposição por `.T`, `.transpose()` e `np.transpose`.
- Normas por `np.linalg.norm`.
- Determinantes por `np.linalg.det`.
- Comparações aproximadas por `np.isclose` e `np.allclose`.

### Sistemas lineares

O repositório utiliza duas abordagens principais:

- Solução direta com `np.linalg.solve`.
- Eliminação gaussiana implementada manualmente.

A eliminação gaussiana monta a matriz aumentada:

~~~text
[A | b]
~~~

Depois, aplica:

- Pivoteamento parcial.
- Eliminação progressiva.
- Substituição retroativa.

A pseudoinversa também é utilizada em matrizes retangulares e sistemas lineares.

### Transformações geométricas

Uma transformação ocorre quando um vetor ou conjunto de vetores é multiplicado por uma matriz:

~~~python
vetor_transformado = matriz @ vetor
~~~

Entre os exemplos estão:

- Escala diferenciada por eixo.
- Escala uniforme.
- Rotação com seno e cosseno.
- Reflexões em relação aos eixos.
- Cisalhamento.
- Verificação do efeito do determinante sobre a área.

### Autovalores e autovetores

Os scripts em `Transformação/` utilizam:

- `np.linalg.eig` para autovalores e autovetores gerais.
- `np.linalg.eigh` para matrizes simétricas.
- `np.linalg.svd` para decomposição em valores singulares.

As implementações também exploram:

- Relação entre matriz original e matriz reconstruída.
- Produto dos autovalores e determinante.
- Ortogonalidade entre autovetores.
- Reconstrução por autodecomposição.
- Reconstrução por SVD.

### Análise de Componentes Principais (PCA)

A análise de componentes principais é demonstrada em:

- `Transformação/principal_component_analysis.py`
- `Aplicações/pca.py`

No exemplo principal:

1. Os dados são separados em coordenadas.
2. A variância original é calculada.
3. Uma instância de PCA é ajustada.
4. Os dados são projetados nas componentes.
5. A variância das componentes é analisada.
6. Os gráficos comparam os dados originais e transformados.

O exemplo Iris primeiro padroniza os atributos, evitando que diferenças de escala dominem o cálculo das componentes.

### SVD e pseudoinversa

`Transformação/singular.py` demonstra que uma matriz pode ser reconstruída a partir de:

~~~python
A = U @ diag(s) @ Vh
~~~

`Transformação/pseudoinversa.py` compara:

- `np.linalg.pinv`.
- Pseudoinversa construída manualmente com SVD.

Esses conceitos são aplicados ao estudo de matrizes que não são quadradas ou não possuem inversa convencional.

### Previsão do preço da pizza

O diretório `Preve_Preco_pizza/` contém uma implementação de regressão linear.

O fluxo de `main.py` é:

1. Ler `planilha.xlsx` com pandas.
2. Selecionar `Diametro` como variável de entrada.
3. Selecionar `Preco` como variável de saída.
4. Ajustar um modelo de regressão linear.
5. Solicitar diâmetros ao usuário.
6. Executar `model.predict`.
7. Exibir a previsão.
8. Encerrar quando o usuário informar zero.

A implementação utiliza `LinearRegression` do scikit-learn.

### Classificação com LinearSVC

O arquivo `adivinha_animal.py` apresenta um exemplo de classificação multiclasse.

A implementação:

- Representa gatos, cachorros e galos como vetores NumPy.
- Associa cada vetor a um rótulo numérico.
- Ajusta um modelo `LinearSVC`.
- Utiliza o vetor `[1, 0, 2]` como exemplo de previsão.
- Converte o rótulo previsto em uma classificação textual.

### Redes neurais didáticas

`Aplicações/rede_neurais.py` demonstra uma passagem direta por uma rede neural utilizando multiplicações matriciais, pesos e bias.

O fluxo apresentado é:

~~~text
A -> multiplicação por W1 -> soma de b1
  -> multiplicação por W2 -> soma de b2
  -> comparação com y
~~~

O exemplo calcula o vetor de erro e sua média, relacionando operações matriciais aos fundamentos de redes neurais.

## Conhecimentos Técnicos Aplicados

### Linguagem Python

A linguagem é aplicada em scripts independentes com:

- Funções.
- Estruturas condicionais.
- Repetições.
- Entrada interativa.
- Operações com listas e arrays.
- Importação de módulos locais.

### NumPy

NumPy é a principal biblioteca de computação numérica utilizada.

O projeto demonstra:

- Criação de arrays.
- Inspeção de dimensões e formatos.
- Broadcasting.
- Operações vetoriais.
- Operações matriciais.
- Geração aleatória.
- Cálculo de normas.
- Resolução de sistemas.
- Cálculo de inversas e determinantes.
- Decomposição espectral.
- SVD.
- Pseudoinversa.

### Visualização científica

Matplotlib é utilizado para:

- Plotar vetores.
- Desenhar retas.
- Comparar sistemas lineares.
- Visualizar vetores antes e depois das transformações.
- Produzir gráficos 2D.
- Inspecionar componentes PCA.

Seaborn complementa a visualização do conjunto Iris. Plotly é utilizado em um exemplo tridimensional.

### Preparação e manipulação de dados

Pandas é utilizado para:

- Criar DataFrames.
- Converter tabelas em arrays NumPy.
- Separar atributos e valores alvo.
- Ler arquivos Excel.

Os scripts também demonstram conceitos como:

- Batch ou conjunto de amostras.
- Features.
- Timesteps.
- Dimensão de dados.
- Dados tabulares.
- Dados visuais.
- Embeddings.

### Aprendizado de máquina

Os exemplos abordam:

- Regressão linear.
- Regularização L1 e L2.
- Classificação com LinearSVC.
- PCA.
- Padronização de dados.
- Comparação entre modelos lineares.

### Validação numérica

O código utiliza:

- `np.allclose` para reconstruções matriciais.
- `np.isclose` para verificar propriedades numéricas.
- Comparação de normas e produtos escalares.
- Verificação de determinantes e matrizes reconstruídas.
- Impressões no terminal para análise dos resultados.
- Gráficos para interpretação visual.

### Organização e estrutura

O projeto adota uma organização temática:

- Conceitos iniciais.
- Vetores.
- Matrizes.
- Operações.
- Transformações.
- Exercícios acadêmicos.
- Aplicações práticas.

Essa divisão permite estudar os conceitos progressivamente e relacionar a teoria matemática com implementações em Python.

## Arquitetura e Fluxo de Execução

O repositório funciona como uma coleção de scripts organizados por assunto. Cada implementação possui seu próprio fluxo de execução, de acordo com o conceito matemático ou aplicação estudada.

O fluxo típico de um script é:

~~~text
Definição dos dados
        ↓
Representação como arrays NumPy
        ↓
Aplicação da operação ou modelo
        ↓
Verificação ou cálculo
        ↓
Exibição no terminal ou em gráfico
~~~

O principal reaproveitamento explícito ocorre em `Transformação/`, onde os scripts importam funções de `plotagem.py`:

~~~python
from plotagem import plot_vectors
~~~

A função `plot_vectors`, localizada em `plotagem.py`, recebe vetores e uma matriz de transformação e desenha:

- Vetores originais.
- Vetores após a multiplicação pela matriz.
- Eixos cartesianos.

Os scripts que utilizam arquivos externos também trabalham com caminhos relativos ao diretório de execução. Por exemplo:

~~~python
df = pd.read_excel("planilha.xlsx")
~~~

Esse exemplo utiliza a planilha localizada em `Preve_Preco_pizza/`.

## Como Executar o Projeto

### Pré-requisitos

- Python instalado.
- pip para instalação de bibliotecas.
- Git para clonar o repositório.
- Ambiente gráfico para scripts que utilizam `matplotlib.pyplot.show()`.

### Clonar o repositório

~~~bash
git clone https://github.com/arthurresendes/Algebra-Linear.git
cd Algebra-Linear
~~~

### Criar um ambiente virtual

**Linux ou macOS:**

~~~bash
python -m venv .venv
source .venv/bin/activate
~~~

**Windows:**

~~~powershell
python -m venv .venv
.venv\Scripts\activate
~~~

### Instalar dependências

Para executar os exemplos que utilizam as principais bibliotecas:

~~~bash
pip install numpy matplotlib pandas scipy scikit-learn seaborn openpyxl plotly
~~~

Para os exemplos que utilizam inteligência artificial e recursos adicionais:

~~~bash
pip install tensorflow torch sentence-transformers ucimlrepo
~~~

### Executar exemplos

A partir da raiz do repositório:

~~~bash
python Vetores/normas.py
python Faculdade/SistemasLineares/metodoGaus1.py
python Aplicações/pca.py
~~~

Para os scripts de transformação:

~~~bash
cd Transformação
python matriz_cisalhamento_rotacao.py
~~~

Outro exemplo:

~~~bash
python eigenvector_eigenvalues.py
~~~

Para o modelo de previsão do preço da pizza:

~~~bash
cd Preve_Preco_pizza
python main.py
~~~

Digite um diâmetro para receber uma previsão ou informe `0` para encerrar.

### Recursos externos

Alguns exemplos utilizam conjuntos de dados e modelos disponibilizados por bibliotecas externas:

- `Aplicações/pca.py` utiliza o conjunto Iris fornecido pelo scikit-learn.
- `representação_dados.py` consulta dados por meio do `ucimlrepo`.
- `representação_dados.py` carrega o modelo `sentence-transformers/all-MiniLM-L6-v2`.
- Os exemplos com TensorFlow e PyTorch utilizam suas respectivas bibliotecas.

## Testes e Validações

O projeto apresenta verificações numéricas e comparações de resultados diretamente nos scripts.

Entre os métodos utilizados estão:

- `np.allclose` para comparar matrizes reconstruídas.
- `np.isclose` para verificar propriedades numéricas.
- Comparação de normas e produtos escalares.
- Verificação de determinantes.
- Análise de matrizes reconstruídas.
- Impressões no terminal.
- Gráficos gerados com Matplotlib.
- Comparação de resultados matemáticos.

Para executar algumas dessas verificações:

~~~bash
python Transformação/singular.py
python Matrizes/matriz_inversa.py
python Faculdade/SistemasLineares/metodoGaus1.py
~~~

Os resultados podem ser analisados no terminal e comparados com as propriedades matemáticas estudadas.

## Considerações Finais

O repositório oferece uma progressão prática de conceitos fundamentais de Álgebra Linear para aplicações numéricas e exemplos introdutórios de aprendizado de máquina.

Os principais conteúdos desenvolvidos incluem:

- Uso de NumPy em operações vetoriais e matriciais.
- Demonstração visual de vetores e transformações.
- Implementação manual de eliminação gaussiana.
- Estudo de matrizes inversas e pseudoinversas.
- Exploração de SVD e autovalores.
- Aplicações de PCA e regularização.
- Exemplos de regressão linear e classificação.
- Exercícios acadêmicos organizados por tema.
- Integração entre conceitos matemáticos, programação e análise de dados.

O objetivo é consolidar conhecimentos de Álgebra Linear por meio de implementações práticas em Python, facilitando a compreensão de como essas operações são utilizadas em computação científica, análise de dados e aprendizado de máquina.
