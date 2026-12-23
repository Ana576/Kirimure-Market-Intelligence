![Kirimurê | Market Intelligence Hub](assets/hero.svg)

# Kirimurê — Market Intelligence Hub

> Case de Business Intelligence aplicado à inteligência de mercado, à educação oceânica e à análise territorial.

[Visão geral](#visão-geral) · [Indicadores](#indicadores) · [Mercado](#inteligência-de-mercado) · [Arquitetura](#arquitetura-analítica) · [Experiência](#contexto-do-projeto) · [Contribuição](#minha-contribuição)

## Visão geral

Como transformar dados educacionais em evidências para avaliar o potencial de expansão de uma solução digital de educação oceânica?

O **Kirimurê Market Intelligence Hub** foi desenvolvido para apoiar essa questão a partir de uma visão integrada do mercado educacional, reunindo indicadores de cobertura escolar, matrículas, segmentação por rede de ensino e oportunidades territoriais.

A proposta analítica é apoiar a priorização de mercados e a avaliação de cenários de implementação — sem confundir potencial de mercado com adesão efetiva ou receita realizada.
## Market Intelligence Dashboard

![Kirimurê - Market Intelligence Hub](assets/dashboard-overview.png)

*Visão executiva de inteligência de mercado, segmentação educacional, oportunidades territoriais e potencial de expansão.*
## Indicadores

![Indicadores de mercado e cobertura territorial](assets/overview.svg)

O painel apresenta um universo potencial de **16.106 escolas** na Bahia, distribuídas entre 13.366 escolas públicas e 2.740 privadas. As 3.345.058 matrículas representam o público educacional identificado no recorte exibido, não estudantes efetivamente atendidos pelo projeto.

### Inteligência territorial

A análise territorial permite compreender a distribuição das escolas e identificar municípios com maior concentração no recorte exibido.

| Município | Escolas |
| :--- | ---: |
| Salvador | 1.432 |
| Feira de Santana | 374 |
| Vitória da Conquista | 246 |
| Camaçari | 223 |
| Juazeiro | 208 |

*Valores reproduzidos do painel de visão geral, sujeitos aos filtros e ao recorte da base.*

## Inteligência de mercado

O modelo utiliza a estrutura **TAM · SAM · SOM** como instrumento de organização do mercado endereçável e das oportunidades de expansão.

| Dimensão | Definição no case | Valor exibido |
| :--- | :--- | ---: |
| TAM | Redes públicas no Brasil (universo total indicado no painel) | 5.596 |
| SAM | Redes públicas na Bahia (mercado endereçável indicado) | 418 |
| SOM | Oportunidade de contratos a simular | Não validado |

As quantidades acima correspondem à contagem de redes indicada no painel, não a valores monetários. Não foram inferidos faturamento, contratos conquistados ou participação de mercado.

### Segmentação e impacto potencial

- **83%** de escolas públicas e **17%** de escolas privadas.
- **8.196** escolas identificadas com educação ambiental.
- **11.984** escolas com internet para aprendizagem.
- **417** municípios com escolas ativas no recorte estadual.

### Receita e cenários

O painel inclui uma frente de projeção de receita para apoiar futuras simulações. Os valores financeiros e o CAGR não estavam validados no recorte apresentado; por esse motivo, não são publicados como resultados.

## Arquitetura analítica

```text
Dados educacionais
       |
       v
Tratamento e organização das bases
       |
       v
Modelagem analítica e indicadores
       |
       v
Segmentação | Mercado | Territórios | Cenários
       |
       v
Power BI — inteligência para tomada de decisão
```

**Tecnologias e abordagens:** Power BI, Power Query, DAX, análise exploratória, inteligência geográfica, dimensionamento de mercado e visualização executiva.

### Estrutura do painel

| Módulo | Foco analítico |
| :--- | :--- |
| Visão Geral | Síntese dos indicadores e oportunidades |
| Mercado e Oportunidades | Dimensionamento e segmentação de mercado |
| Impacto Educacional | Indicadores de alcance educacional potencial |
| Territórios | Distribuição geográfica e oportunidades |
| Escolas | Universo escolar e redes de ensino |
| Receita e Cenários | Estrutura de simulação e avaliação de cenários |

[Notas sobre interpretação dos indicadores](documentation/metricas.md)

## Contexto do projeto

O Kirimurê foi concebido como uma iniciativa coletiva relacionada à educação oceânica e à tecnologia educacional. O case analítico integra a experiência desenvolvida durante a trajetória da equipe no **Ocean Hackathon**, com a conquista da etapa regional em Salvador e a participação na final internacional em Brest, na França.

## Minha contribuição

**Ana Vitória Rodrigues — Business Intelligence & Data Analytics**

Minha participação concentrou-se na construção da solução de inteligência de mercado: organização e análise de dados educacionais, dimensionamento do mercado, indicadores, análise territorial e visualização executiva em Power BI.

Este repositório é um registro de portfólio da minha contribuição individual. Não representa a totalidade do projeto coletivo, nem implica participação atual na equipe ou representação institucional do Kirimurê.

## Dados e disponibilidade

A publicação apresenta a documentação analítica e os indicadores agregados visíveis no dashboard. O arquivo PBIX, bases completas, materiais internos, premissas comerciais e identidade visual institucional não integram esta versão.

Os indicadores devem ser interpretados no contexto do recorte utilizado e não como resultados comprovados de implantação. As fontes originais, os filtros e a metodologia precisam ser consultados antes de utilizar os números para decisões externas.

---

**Ana Rodrigues** · Business Intelligence & Data Analytics  
[GitHub @Ana576](https://github.com/Ana576)
