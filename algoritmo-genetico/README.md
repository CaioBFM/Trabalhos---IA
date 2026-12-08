# Trabalho Prático 06 — Algoritmo Genético

**Universidade Federal de Lavras (UFLA)**  
**Disciplina:** GCC128 — Inteligência Artificial  
**Professor:** Ahmed Ali Abdalla Esmin

## Alunos

- Caio Bueno Finocchio Martins
- Lana da Silva Miranda

## 1. Objetivo

Implementar um algoritmo genético (AG) para minimizar a função quadrática $f(x)=x^2-3x+4$, no domínio $x\in[-10,20]$.

O mínimo analítico é $x^*=1{,}5$, com $f(x^*)=1{,}75$. Esses valores são usados somente para avaliar a precisão das soluções, sem orientar a busca do algoritmo.

## 2. Modelagem e operadores

Os operadores genéticos foram implementados manualmente em Python, com NumPy para operações numéricas, Pandas para organização dos resultados e Matplotlib para visualização.

| Componente | Implementação |
| --- | --- |
| Codificação | Real: cada indivíduo representa um valor de x |
| Inicialização | Distribuição uniforme no domínio |
| Aptidão | $\operatorname{fitness}(x)=-f(x)$; maior aptidão corresponde a menor custo |
| Seleção | Torneio com três indivíduos distintos |
| Cruzamento | BLX-α, com dois filhos amostrados no intervalo expandido dos pais |
| Mutação | Perturbação gaussiana aplicada probabilisticamente a cada filho |
| Elitismo | Preservação de um indivíduo de maior aptidão |
| Parada | 100 gerações evolutivas, além da geração inicial (0) |

Os valores produzidos por cruzamento e mutação são limitados ao domínio. O elitismo preserva a melhor aptidão entre gerações. A diversidade é medida pelo desvio padrão populacional dos valores de x.

## 3. Instalação e execução

**Pré-requisitos:** Python 3 e um ambiente Jupyter local, como o VS Code com as extensões Python e Jupyter.

Caso esteja utilizando o ZIP da entrega, extraia-o e abra a pasta que contém `algoritmo_genetico.ipynb`. Para obter o projeto pelo GitHub:

```bash
git clone https://github.com/CaioBFM/Trabalhos---IA.git
cd Trabalhos---IA/algoritmo-genetico
```

### Ubuntu / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

1. Abra `algoritmo_genetico.ipynb` no VS Code.
2. Selecione o kernel Python do ambiente `.venv`.
3. Execute **Run All** (Executar tudo), a partir da pasta do notebook.

O notebook executa os testes, a bateria experimental, a geração dos gráficos e a análise. Não requer chaves de API ou serviços externos. As saídas já estão salvas para consulta; executar novamente as células experimentais regenera os CSVs e gráficos (os tempos de execução podem variar).

## 4. Metodologia experimental

Foram avaliados cinco cenários, com 30 execuções por cenário e as mesmas sementes de 42 a 71, totalizando **150 execuções** e **15.150 registros de evolução** (101 gerações registradas por execução).

| Cenário | População | Taxa de mutação |
| --- | ---: | ---: |
| A — Mutação baixa | 30 | 1% |
| B — Referência | 30 | 5% |
| C — Mutação alta | 30 | 20% |
| D — População pequena | 10 | 5% |
| E — População grande | 100 | 5% |

Parâmetros comuns: 100 gerações, cruzamento de 80%, torneio de tamanho 3, um elite, α = 0,5 e σ = 1.

A comparação A/B/C avalia a taxa de mutação mantendo a população constante; B/D/E avalia o tamanho da população mantendo a mutação constante. Cada execução é considerada bem-sucedida quando o melhor indivíduo atinge erro absoluto $|x-1{,}5|\leq 0{,}001$. A tolerância é uma métrica experimental, não um critério de parada.

## 5. Resultados

| Cenário | Sucesso | Erro final mediano em x | Geração mediana até o alvo | Avaliações medianas até o alvo |
| --- | ---: | ---: | ---: | ---: |
| A | 30/30 (100%) | 6,45 × 10⁻⁹ | 7 | 240 |
| B | 30/30 (100%) | 1,32 × 10⁻⁸ | 7 | 240 |
| C | 30/30 (100%) | 8,96 × 10⁻⁹ | 7 | 240 |
| D | 10/30 (33,3%) | 8,42 × 10⁻³ | 22,5 | 235 |
| E | 30/30 (100%) | 5,46 × 10⁻⁹ | 5 | 600 |

As medianas de gerações e avaliações até o alvo consideram somente as execuções bem-sucedidas. Os erros finais incluem todas as execuções, inclusive as 20 falhas de D. Foram 130 sucessos nas 150 execuções.

![Comparação da convergência por tamanho da população](resultados/graficos/05_convergencia_populacao.png)

### Análise

- **Mutação:** A, B e C apresentaram 100% de sucesso e a mesma mediana de sete gerações até a tolerância. A diversidade final mediana aumentou com a taxa de mutação; C apresentou a maior dispersão dos erros finais entre esses três cenários.
- **População:** D apresentou menor confiabilidade e diversidade final mediana próxima de zero, resultado compatível com perda de diversidade antes de atingir a precisão desejada. E obteve menor erro final mediano e menor dispersão dos erros que B, D e os demais cenários.
- **Custo:** E chegou ao alvo em cinco gerações medianas, contra sete de B, mas consumiu 600 avaliações medianas, contra 240. Uma execução completa realiza N × 101 avaliações, incluindo a população inicial e os indivíduos preservados por elitismo.
- **Orçamento comum:** considerando a última geração completa disponível até 1.000 avaliações, o erro mediano de B foi 1,32 × 10⁻⁸, enquanto E apresentou 9,09 × 10⁻⁶. B utiliza 990 avaliações nesse ponto e E utiliza 1.000; a comparação considera o mesmo limite de orçamento, não necessariamente a mesma quantidade efetivamente usada.
- **Limitações:** a função é quadrática, unidimensional e unimodal. O elitismo foi mantido constante, portanto seu efeito isolado não foi medido. Próximo ao mínimo, o arredondamento em ponto flutuante pode ocultar diferenças no valor da função objetivo; por isso o erro em x é especialmente informativo.

![Convergência considerando as avaliações da função objetivo](resultados/graficos/06_convergencia_avaliacoes.png)

Nas configurações avaliadas, populações de 30 indivíduos apresentaram um equilíbrio favorável entre confiabilidade e custo em avaliações. Os resultados não permitem generalizar a superioridade de uma configuração para outras funções de otimização.

## 6. Organização dos arquivos

```text
algoritmo-genetico/
├── algoritmo_genetico.ipynb
├── requirements.txt
├── README.md
├── Relatorio_Algoritmo_Genetico.pdf
└── resultados/
    ├── configuracoes.csv
    ├── execucoes.csv
    ├── evolucao.csv
    ├── resumo.csv
    └── graficos/
```

- `algoritmo_genetico.ipynb`: modelagem, operadores, ciclo evolutivo, nove grupos de testes, experimentos, visualizações e discussão.
- `configuracoes.csv`: parâmetros e sementes de cada cenário.
- `execucoes.csv`: métricas individuais das 150 execuções, incluindo sucesso e tempo de execução.
- `evolucao.csv`: métricas de cada geração, incluindo melhor aptidão, aptidão média e diversidade.
- `resumo.csv`: estatísticas descritivas e taxas de sucesso por cenário.
- `graficos/`: nove visualizações experimentais.

## 7. Relatório e vídeo

- [Relatório técnico](Relatorio_Algoritmo_Genetico.pdf)
- Vídeo de apresentação: link pendente de gravação e publicação.
