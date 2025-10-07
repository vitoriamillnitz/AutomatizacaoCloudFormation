# ⚙️ Desafio DIO: Automatizando Infraestrutura Completa com AWS CloudFormation

## 🎯 Visão Geral do Projeto

Este repositório registra o processo de implementação de uma **infraestrutura automatizada e completa** na Amazon Web Services (AWS) utilizando o **AWS CloudFormation**. Diferente de um *deploy* simples, o foco foi na criação de um ambiente que simula um cenário real, com componentes de rede, segurança e computação provisionados de forma coesa e escalável.

O uso do **CloudFormation** garantiu que todos os recursos fossem provisionados de maneira **declarativa**, **consistente** e **repetível**, solidificando os princípios de **Infraestrutura como Código (IaC)**.

---

## ☁️ Arquitetura Automatizada

A Stack implementada neste desafio provisiona os seguintes componentes, essenciais para uma aplicação web básica na AWS:

### Recursos Provisionados

| Componente (Tipo) | Descrição |
| :--- | :--- |
| `AWS::EC2::VPC` | Uma **Virtual Private Cloud (VPC)** isolada, base para toda a infraestrutura. |
| `AWS::EC2::Subnet` | **Subnets Públicas e Privadas** para segregação de recursos (ex: servidor web e banco de dados). |
| `AWS::EC2::InternetGateway` | Componente para permitir comunicação entre a VPC e a internet. |
| `AWS::EC2::SecurityGroup` | Regras de segurança para controlar o tráfego de entrada e saída, isolando os recursos. |
| `AWS::EC2::Instance` | Uma ou mais instâncias EC2, possivelmente configuradas com **UserData** para automação de *bootstrapping*. |

### Diagrama Simplificado da Stack
