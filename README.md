 📊 ALURASTORE - Análise de Dados

> Análise completa de vendas e desempenho da ALURASTORE com visualizações interativas em Python



 📋 Sobre o Projeto

Este projeto realiza uma análise detalhada dos dados de vendas da **ALURASTORE**, uma rede de 4 lojas virtuais. O notebook utiliza técnicas de análise de dados com **Pandas** e **Matplotlib** para extrair insights valiosos sobre faturamento, categorias de produtos, avaliações de clientes e produtos mais/menos vendidos.

**Autor:** Pedro Vinícius Curvêlo de Araújo



 🎯 Objetivos da Análise

1. **Faturamento por Loja** - Comparar o desempenho financeiro de todas as lojas
2. **Vendas por Categoria** - Identificar quais categorias são mais vendidas
3. **Avaliação dos Clientes** - Medir a satisfação média em cada loja
4. **Produtos Mais/Menos Vendidos** - Identificar produtos populares e aqueles com baixo desempenho







 🛠️ Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **Python** | 3.x | Linguagem principal |
| **Pandas** | - | Manipulação e análise de dados |
| **Matplotlib** | - | Criação de visualizações |
| **NumPy** | - | Operações numéricas |



 📊 Principais Análises

 1. Faturamento Total por Loja
- Calcula a soma total de preços para cada loja
- Compara o desempenho financeiro através de gráfico de barras
- Identifica a loja com maior e menor faturamento

**Lojas analisadas:**
- Loja 1
- Loja 2
- Loja 3
- Loja 4

 2. Quantidade de Vendas por Categoria
- Agrupa dados por categoria de produto
- Visualiza a distribuição de vendas entre categorias
- Identifica categorias mais populares

**Método utilizado:** `value_counts()` do Pandas

 3. Avaliação Média dos Clientes
- Calcula a média de avaliações para cada loja
- Indica o nível de satisfação dos clientes
- Compara a qualidade de serviço entre lojas

**Métrica:** Escala de avaliação (presumivelmente 1-5)

### 4. Produtos Mais e Menos Vendidos
- **Top 10** produtos mais vendidos - identifica best-sellers
- **Bottom 10** produtos menos vendidos - identifica itens problemáticos
- Visualizações em gráficos horizontais para melhor leitura


## 📈 Insights Esperados

Após executar o notebook, você terá:

✅ Gráfico comparativo de faturamento entre lojas  
✅ Distribuição de vendas por categoria  
✅ Avaliações médias e satisfação do cliente  
✅ Ranking dos 10 produtos mais vendidos  
✅ Identificação dos 10 produtos com menor demanda  



💡 Sugestões de Melhoria

Com base nesta análise, recomenda-se:

1. **Estratégia por Loja** - Focar em melhorias nas lojas com menor faturamento
2. **Gestão de Estoque** - Aumentar stock dos top 10 produtos; revisar ou descontinuar os menos vendidos
3. **Satisfação do Cliente** - Investigar lojas com avaliações mais baixas
4. **Desenvolvimento de Categorias** - Investir em marketing para categorias menos exploradas


 📊 Visualizações Incluídas

O notebook contém os seguintes gráficos:

- 📊 **Gráfico de Barras**: Faturamento por loja
- 📊 **Gráfico de Barras**: Quantidade de vendas por categoria
- 📊 **Gráfico de Barras**: Avaliação média por loja
- 📊 **Gráfico Horizontal**: Top 10 produtos mais vendidos
- 📊 **Gráfico Horizontal**: Bottom 10 produtos menos vendidos

Todos os gráficos incluem:
- Títulos e rótulos claros
- Formatação profissional
- Cores distintas para melhor visualização

---

 📝 Dados

**Fonte dos dados:** Dataset ALURASTORE do repositório oficial da Alura

**Colunas principais:**
- `Preço` - Valor de cada transação
- `Categoria do Produto` - Classificação da categoria
- `Produto` - Nome do produto
- `Avaliação da compra` - Score de satisfação do cliente
- `Loja` - Identificação da loja (1, 2, 3 ou 4)



🤝 Contribuições

Sugestões de melhorias ou análises adicionais são bem-vindas!




📧 Contato

**Autor:** Pedro Vinícius Curvêlo de Araújo



 🎓 Referências

- [Documentação Pandas](https://pandas.pydata.org/docs/)
- [Documentação Matplotlib](https://matplotlib.org/contents.html)
- [Alura - Cursos de Data Science](https://www.alura.com.br/)

---

**Última atualização:** 2026  
**Status:** ✅ Análise Completa
