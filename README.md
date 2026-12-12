 <h1 align="center"> Notebook didático sobre o XGBoost com uma analise preditiva de um dataset sobre supercondutores </h1>

## Sobre o projeto 
Neste repositório, temos um notebook que explica o que é o algoritmo XGBoost e suas funcionalidades. Além disso, temos o uso desta biblioteca na criação de modelos para prever a temperatura crítica de diversos materiais. Os resultados também foram estudados por meio de gráficos. Por fim, foi possível observar nesse projeto a comparação dos resultados com outro algoritmo (a floresta aleatória)

## Instalação 

Pré-requisito: [Conda](https://docs.conda.io/en/latest/) instalado. Para executar o projeto:

1. Clone o repositório e acesse a pasta:

```bash
git clone https://github.com/camilapangrassio/Analise-de-supercondutores-com-XGBoost
cd [NOME DA PASTA DO REPOSITÓRIO]
```

2. Crie o ambiente virtual a partir do `environment.yml`:

```bash
conda env create -f environment.yml
```

3. Ative o ambiente:

```bash
conda activate [NOME DO AMBIENTE]
```

4. Inicie o Jupyter Lab:

```bash
jupyter lab
```

5. Abra o arquivo Criatura 1.ipynb. Caso as células não estejam executadas, clique em `Restart Kernel and Run All Cells`.

## Principais Resultados 

Foi possível concluir que o XGBoost, com os seus hiperparâmetros otimizados, teve bons resultados em comparação com a floresta aleatória por exemplo. O seu alto poder de corrigir os seus erros sequencialmente é um dos principais motivos desse modelo ser tão forte para fazer previsões.

# Autora do projeto 
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/camilapangrassio">
        <img src="https://github.com/camilapangrassio.png" width="100" alt="Foto de Camila Pangrassio"><br>
        <sub><b>Camila Pangrassio</b></sub>
      </a>
    </td>
  </tr>
</table>

## Licença

Este projeto está licenciado sob a GPL-3.0. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
