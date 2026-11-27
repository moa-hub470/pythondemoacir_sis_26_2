Trabalho Bimestral — Análise Exploratória de Dados
Tema: Mercado de videogames e vendas globais
Aluno: Moacir Oliveira Pereira Antunes
Disciplina: Análise Exploratória de Dados
Linguagem: Python
Bibliotecas: Pandas e Matplotlib
Objetivo
Investigar dados reais de vendas de videogames, identificando padrões relacionados a gêneros, plataformas, editoras e regiões de venda. A análise utiliza estatísticas descritivas e visualizações para transformar os dados em informações compreensíveis.
Sobre a base
A base Video Game Sales reúne registros de jogos comercializados em diferentes plataformas. Cada linha representa um título em uma plataforma, com ano de lançamento, gênero, editora e estimativas de vendas por região. As vendas estão expressas em milhões de unidades.

Fonte dos dados: Kaggle — Video Game Sales (Gregorut), cópia pública em GitHub para facilitar o carregamento no Google Colab.
https://www.kaggle.com/datasets/gregorut/videogamesales
Cópia utilizada: https://raw.githubusercontent.com/Aranaur/aranaur.rbind.io/main/datasets/video_games_sales/vgsales.csv
Observação: a base original foi compilada a partir de dados do VGChartz e representa principalmente vendas físicas registradas. Ela não deve ser interpretada como um retrato completo das vendas digitais ou do mercado atual.
0 — Importação das bibliotecas e carregamento da base
O código abaixo carrega a base real diretamente da fonte pública. Em seguida, salva uma cópia local com o nome solicitado para a entrega. Assim, ao executar esta célula no Colab, o arquivo CSV completo será criado automaticamente na pasta de trabalho.
1 — Contexto e informações gerais
A base escolhida permite observar como os jogos se distribuem entre diferentes gêneros e plataformas, além de comparar o desempenho comercial em regiões como América do Norte, Europa e Japão.

A função info() apresenta os tipos de dados e a quantidade de valores preenchidos em cada coluna. A função shape informa o tamanho da tabela.
Tratamento inicial dos dados
A coluna Year pode conter valores ausentes ou registros não numéricos. Vamos convertê-la para formato numérico e criar uma cópia tratada para as análises que dependem do ano. Os demais dados são mantidos para não descartar informações desnecessariamente.
2 — Estatísticas descritivas
Nesta etapa são utilizadas funções do Pandas para calcular médias, contagens, valores mínimos e máximos. O método describe() resume as colunas numéricas, enquanto mean(), min() e max() permitem observar indicadores específicos.
Vendas médias por gênero
A tabela abaixo compara a média de vendas globais dos jogos de cada gênero. A média ajuda a observar o desempenho típico por categoria, enquanto a soma representa o volume acumulado de vendas.
3 — Visualização dos dados
Os gráficos foram personalizados com título, identificação dos eixos e cores. O primeiro compara o volume total de vendas por gênero. O segundo apresenta a evolução das vendas globais por ano de lançamento.
Gráfico adicional — Plataformas com maior volume de vendas
Este gráfico apresenta as dez plataformas com maior soma de vendas globais. Ele permite comparar a participação histórica das plataformas registradas na base.
4 — Conclusão
A análise exploratória permite comparar o desempenho comercial dos videogames de acordo com gênero, plataforma e ano de lançamento. As tabelas estatísticas mostram a distribuição e a variação das vendas, enquanto os gráficos facilitam a identificação das categorias e plataformas com maior volume acumulado.

É importante considerar que vendas totais e vendas médias respondem a perguntas diferentes: um gênero pode apresentar o maior volume total por possuir mais jogos cadastrados, sem necessariamente ter a maior média por título. Da mesma forma, os dados históricos não representam todo o mercado atual, pois a base possui limitações de cobertura e pode não incluir adequadamente vendas digitais.

Conclui-se que a análise de dados ajuda a compreender tendências do setor de games e demonstra como o Pandas e a visualização gráfica podem apoiar a interpretação de grandes conjuntos de informações.
5 — Referências
- Gregorut. Video Game Sales. Kaggle. https://www.kaggle.com/datasets/gregorut/videogamesales
- Cópia pública utilizada para leitura automatizada: https://raw.githubusercontent.com/Aranaur/aranaur.rbind.io/main/datasets/video_games_sales/vgsales.csv
- Documentação Pandas: https://pandas.pydata.org/docs/
- Documentação Matplotlib: https://matplotlib.org/stable/
