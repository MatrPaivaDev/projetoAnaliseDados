# Análise de cancelamento de clientes com Python

Projeto de análise exploratória para investigar padrões associados ao cancelamento de clientes e discutir possíveis ações de retenção.

> **Transparência:** este é um **projeto guiado** desenvolvido durante o **curso Hashtag**. A empresa e os **dados fictícios** foram fornecidos para fins educacionais; portanto, não representam uma consultoria ou resultado empresarial real.

## Objetivo

A análise procura responder:

1. Qual é a proporção de clientes que cancelaram?
2. Quais características aparecem associadas ao cancelamento?
3. Que ações poderiam ser investigadas pela empresa?
4. Como a taxa se comporta em um cenário exploratório com filtros?

## Base de dados

A base original possui 881.666 registros e 12 colunas:

- identificação e perfil do cliente;
- tempo de relacionamento e frequência de uso;
- ligações para o call center e dias de atraso;
- tipo de assinatura e duração do contrato;
- gasto total, última interação e indicação de cancelamento.

Para manter o repositório leve, a pasta `data/` contém uma amostra determinística de 5.000 registros completos, com as duas classes da variável `cancelou`. A base completa não é publicada neste repositório.

## Etapas da análise

1. Carregamento e inspeção dos dados.
2. Remoção do identificador da análise e tratamento de registros incompletos.
3. Cálculo da distribuição de cancelamentos.
4. Comparação visual de variáveis com a situação de cancelamento.
5. Simulação descritiva de um subconjunto com regras relacionadas a contrato, atraso e atendimento.

## Principais observações da base original

Na análise completa, 56,7% dos registros estavam marcados como cancelados. Os gráficos indicaram associações mais fortes com:

- contratos mensais;
- maior quantidade de ligações para o call center;
- maior número de dias de atraso.

Ao filtrar contratos mensais, atrasos acima de 20 dias e clientes com mais de quatro ligações, a proporção de cancelamentos no subconjunto restante foi de 18,4%. Isso corresponde a uma diferença de **38,3 pontos percentuais**.

Esse valor é apenas um **cenário simulado** por filtragem. Ele não demonstra que as medidas causariam a redução, pois clientes foram retirados do cálculo e não acompanhados após uma intervenção. Para testar impacto real, seriam necessários dados posteriores e um desenho de avaliação, como um experimento controlado.

## Possíveis ações para investigação

- avaliar incentivos para contratos trimestrais e anuais;
- criar alertas para clientes com recorrência de contatos no call center;
- desenvolver uma abordagem preventiva para clientes com pagamentos em atraso.

Essas ações são hipóteses levantadas pela análise, não recomendações validadas causalmente.

## Tecnologias

- Python 3.12
- pandas
- Plotly
- Jupyter Notebook

## Como executar

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/analise_cancelamentos.ipynb
```

Execute o comando a partir da raiz deste projeto. Como o repositório utiliza uma amostra, os percentuais calculados no notebook podem apresentar pequenas diferenças em relação à base original.

## Estrutura

```text
.
├── data/
│   └── cancelamentos_amostra.csv
├── notebooks/
│   └── analise_cancelamentos.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Créditos

Projeto educacional desenvolvido por Matheus Paiva com base em uma aula e nos materiais fornecidos pelo curso Hashtag.

## Licença

Distribuído sob a licença MIT. Consulte `LICENSE`.
