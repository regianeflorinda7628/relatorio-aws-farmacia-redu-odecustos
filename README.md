# Relatório de Implementação de Serviços AWS para Redução de Custos em Farmácias

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Projeto](https://img.shields.io/badge/Projeto-Acadêmico-blue)

---

## Introdução

Este relatório apresenta o processo de implementação de serviços da AWS com o objetivo de reduzir custos operacionais em farmácias, utilizando recursos de armazenamento, banco de dados e computação em nuvem.

A proposta consiste em analisar e implementar três serviços da AWS que possibilitam otimização de custos, escalabilidade e melhor gerenciamento de recursos tecnológicos, contribuindo para maior eficiência na gestão de dados e infraestrutura da empresa.

---

## Descrição do Projeto

O projeto foi dividido em três etapas, cada uma focada na utilização de um serviço específico da AWS voltado para otimização de custos.

---

### Etapa 1

Nome da ferramenta: Amazon S3 Intelligent-Tiering

Foco: Otimização de custos de armazenamento.

Descrição de uso:
O Amazon S3 Intelligent-Tiering permite a movimentação automática de dados entre diferentes camadas de armazenamento com base na frequência de acesso. Essa funcionalidade reduz custos ao armazenar arquivos menos acessados em camadas mais econômicas, sendo especialmente útil para dados históricos de clientes ou registros de compras realizadas com menor frequência.

### Etapa 2

Nome da ferramenta: Amazon DynamoDB

Foco: Redução de custos através de escalabilidade automática.

Descrição de uso:
O Amazon DynamoDB oferece modos de capacidade sob demanda e auto scaling, permitindo que a aplicação utilize apenas os recursos necessários conforme a demanda. Dessa forma, a farmácia paga somente pelo que for efetivamente utilizado, garantindo equilíbrio entre desempenho, disponibilidade e controle de custos operacionais.

### Etapa 3

Nome da ferramenta: Amazon EC2

Foco: Escalabilidade e otimização de recursos computacionais.

Descrição de uso:
O Amazon EC2 permite executar servidores virtuais na nuvem com diferentes configurações de hardware. Isso possibilita testar e selecionar instâncias com o melhor custo-benefício para as necessidades da farmácia, além de permitir escalabilidade conforme o crescimento da demanda, evitando gastos desnecessários com infraestrutura subutilizada.

---

## Arquitetura da Solução

A solução proposta utiliza serviços da AWS para otimizar custos operacionais da farmácia:

- **Amazon S3 Intelligent-Tiering** para armazenamento otimizado de dados
- **Amazon DynamoDB** para gerenciamento de dados com escalabilidade automática
- **Amazon EC2** para execução de aplicações e sistemas internos

Fluxo simplificado da arquitetura:

Usuários / Sistema da Farmácia  
↓  
Amazon EC2 (Aplicação)  
↓  
Amazon DynamoDB (Banco de Dados)  
↓  
Amazon S3 (Armazenamento de arquivos e históricos)

---

## Conclusão

A implementação dos serviços AWS na farmácia tem como objetivo principal otimizar os custos relacionados à infraestrutura tecnológica, mantendo ao mesmo tempo alta disponibilidade, segurança e escalabilidade.

Com a utilização do Amazon S3 Intelligent-Tiering, Amazon DynamoDB e Amazon EC2, espera-se melhorar o gerenciamento de dados, reduzir custos com armazenamento e processamento e garantir maior eficiência operacional. Recomenda-se a continuidade da utilização dessas soluções e a análise de novos serviços da AWS que possam contribuir para a evolução tecnológica da empresa.

---

## Anexos

- Documentação dos serviços AWS utilizados

- Arquitetura proposta da solução

---

## Assinatura do Responsável pelo Projeto:

Regiane Florinda

---

## Autora

Projeto desenvolvido por **Regiane Florinda**

GitHub: https://github.com/regianeflorinda7628
