# Sistema de Monitoramento de Consumo Energético e Sustentabilidade

## Sprint 2 – Energia e Sustentabilidade

### Integrantes

* André Debiazzi — RM 569068
* Lucas Barros — RM 571528
* Renan Eskildssen — RM 571097
* Kaique da Silva Assis — RM 572718
* Vinicius Cristal de Oliveira — RM 572049

## Vídeo Demonstrativo

Link do vídeo:

https://youtu.be/aNgjf3nJ6EI

---

# 1. Introdução

O presente projeto tem como objetivo desenvolver um protótipo funcional capaz de monitorar o consumo de energia elétrica de diferentes equipamentos utilizados no cotidiano, contribuindo para a conscientização sobre eficiência energética e sustentabilidade.

O sistema foi implementado em Python e simula o consumo de dispositivos residenciais e de mobilidade elétrica, permitindo a análise do impacto energético de cada equipamento.

A proposta demonstra como a tecnologia pode auxiliar na gestão inteligente de recursos energéticos, identificando padrões de consumo e incentivando práticas mais sustentáveis.

---

# 2. Funcionalidade Operacional Demonstrada

A principal funcionalidade do sistema consiste no cálculo automático do consumo energético de diferentes equipamentos a partir do tempo de utilização informado pelo usuário.

Equipamentos monitorados:

* Celular em carregamento
* Secador de cabelo
* Chuveiro elétrico
* Carro elétrico em carregamento

O usuário informa o tempo de utilização de cada equipamento e o sistema calcula automaticamente o consumo em quilowatt-hora (kWh), além de apresentar o consumo total.

Essa funcionalidade demonstra a capacidade do sistema de coletar dados, processá-los e gerar informações úteis para o controle do uso de energia.

---

# 3. Componentes Utilizados

## Linguagem Python

A linguagem Python foi escolhida devido a:

* Facilidade de implementação
* Baixo custo de desenvolvimento
* Alta legibilidade do código
* Ampla utilização em projetos de automação e análise de dados

## Variáveis de Entrada

O sistema utiliza as seguintes variáveis:

* tempo_minutos_celular
* tempo_minutos_secador
* tempo_minutos_banho
* tempo_horas_carro

Essas variáveis recebem os tempos de utilização informados pelo usuário.

## Módulo de Processamento

O processamento realiza:

* Conversão de minutos para horas
* Cálculo do consumo energético individual
* Soma do consumo total
* Exibição dos resultados

---

# 4. Arquitetura do Sistema

Fluxo de funcionamento:

```text
Entrada de Dados
       ↓
Processamento
       ↓
Cálculo do Consumo
       ↓
Relatório de Consumo
```

Essa arquitetura foi escolhida por sua simplicidade, eficiência e facilidade de manutenção.

Possíveis expansões futuras:

* Inclusão de novos equipamentos
* Integração com sensores reais
* Criação de dashboards
* Aplicação de inteligência artificial para previsão de consumo

---

# 5. Eficiência Energética e Sustentabilidade

## Eficiência Energética

O sistema contribui para:

* Monitoramento do consumo energético
* Identificação de equipamentos de alto consumo
* Apoio à tomada de decisão para redução do desperdício
* Incentivo ao uso consciente da eletricidade

## Sustentabilidade

O projeto promove:

* Redução do desperdício de recursos
* Consumo responsável
* Conscientização sobre impactos ambientais
* Incentivo ao uso de soluções energéticas mais limpas

---

# 6. Dados Gerados pelo Sistema

O sistema produz informações como:

* Consumo do celular (kWh)
* Consumo do secador (kWh)
* Consumo do chuveiro (kWh)
* Consumo do carro elétrico (kWh)
* Consumo total (kWh)

Esses dados podem ser utilizados para análises energéticas e identificação de oportunidades de economia.

---

# 7. Exemplo de Aplicação Prática

Em uma residência, o sistema pode ser utilizado para monitorar diariamente o tempo de uso dos equipamentos elétricos e calcular seu impacto no consumo total de energia.

Em uma escala maior, o mesmo conceito pode ser aplicado por empresas, concessionárias e órgãos públicos para estimar demandas energéticas e planejar investimentos em infraestrutura sustentável.

---

# 8. Viabilidade Técnica da Solução

A prova de conceito demonstrou que o sistema é tecnicamente viável.

Os cálculos foram executados corretamente, os resultados foram apresentados de forma clara e a arquitetura escolhida mostrou-se adequada para futuras expansões.

Além disso, a utilização da linguagem Python torna a solução acessível, escalável e de fácil manutenção.

---

# 9. Conclusão

O protótipo desenvolvido cumpriu o objetivo de demonstrar uma funcionalidade operacional relacionada ao monitoramento do consumo energético.

A solução permite calcular e analisar o consumo de diferentes equipamentos elétricos, contribuindo para a conscientização sobre eficiência energética e sustentabilidade.

Os resultados obtidos comprovam a viabilidade técnica inicial do sistema e demonstram seu potencial para aplicações futuras em ambientes residenciais, empresariais e governamentais, auxiliando na gestão inteligente dos recursos energéticos e na promoção de práticas sustentáveis.
