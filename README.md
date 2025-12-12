# Minigame de Escalada: Multiagentes

**Disciplina:** Introdução à Inteligência Artificial  
**Semestre:** 2025.2  
**Professor:** ANDRE LUIS FONSECA FAUSTINO  
**Turma:** T03  

## Integrantes do Grupo
* Jefferson Bruno Filgueira Soares (20250064943)

## Descrição do Projeto

Este projeto desenvolve uma simulação de um agente em um ambiente de escalada estocástico, modelado como um grid de custos variáveis onde o objetivo é alcançar o cume passando por checkpoints obrigatórios e minimizando o desgaste energético.

Para solucionar este problema, foram implementados e comparados os algoritmos de Busca em Largura (BFS), Busca em Profundidade (DFS) e A* (A-Star). A análise dos resultados demonstrou que, enquanto a BFS garante a menor distância geométrica, o algoritmo A* oferece a solução mais eficiente para o domínio, equilibrando o custo computacional com a otimização da "energia" do agente ao utilizar heurísticas que consideram a dificuldade do terreno.

## Guia de Instalação e Execução

1. **Baixe o arquivo do Notebook:**
   * Neste repositório, localize o arquivo com extensão `.ipynb` (ex: `Simulacao_Escalada.ipynb`) e faça o download para o seu computador.

2. **Acesse o Google Colab:**
   * Vá para [colab.research.google.com](https://colab.research.google.com/).

3. **Faça o Upload:**
   * No menu do Colab, selecione a aba **Upload**.
   * Arraste ou selecione o arquivo `.ipynb` que você baixou no passo 1.

4. **Execute o Processo:**
   * Com o notebook aberto, vá no menu superior em **Ambiente de execução** (Runtime) e clique em **Executar tudo** (Run all).
   * Role a página para visualizar a geração do mapa e os resultados dos algoritmos.
