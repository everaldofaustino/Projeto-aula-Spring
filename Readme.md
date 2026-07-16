# 🚀 Desafio: Componentes e Injeção de Dependência (Spring Boot)

Este projeto foi desenvolvido como parte do curso **Formação Desenvolvedor Moderno** da [DevSuperior](https://devsuperior.com.br). O objetivo principal é criar um sistema para calcular o valor total de um pedido, aplicando uma porcentagem de desconto e calculando o frete, utilizando boas práticas de arquitetura, componentes e injeção de dependência com **Spring Boot**.

## 📋 Regras de Negócio

O cálculo do valor total do pedido consiste em aplicar o desconto ao valor básico e adicionar o valor do frete.

###  Tabela de Frete
O valor do frete é calculado com base no **valor básico do pedido (sem desconto)**:

| Valor básico do pedido                  | Frete |
|:----------------------------------------| :--- |
| Abaixo de R$ 100,00                     | R$ 20,00 |
| De R\$ 100,00 até R$ 200,00 (exclusive) | R$ 12,00 |
| R$ 200,00 ou mais                       | Grátis (R$ 0,00) |

## 🏗️ Arquitetura e Design

O projeto foi estruturado seguindo o padrão de **Injeção de Dependência** e **Separação de Responsabilidades (SoC)**:

* **`Order`**: Classe/Entidade que representa o pedido (código, valor básico, porcentagem de desconto).
* **`ShippingService`**: Componente Spring (`@Service`) responsável exclusivamente pelas regras de cálculo de frete.
* **`OrderService`**: Componente Spring (`@Service`) responsável pelo cálculo do total do pedido. Ele recebe o `ShippingService` via injeção de dependência para delegar o cálculo do frete.

## 🛠️ Tecnologias Utilizadas

* **Java** (17+)
* **Spring Boot** (Spring Core / Injeção de Dependência)
* **Maven** (Gerenciamento de dependências)

## 🧪 Exemplos de Uso

Abaixo estão alguns cenários de teste baseados nos dados de entrada e saída esperados:

**Exemplo 1:**
* **Entrada:** Código: `1034` | Básico: `150.00` | Desconto: `20.0%`
* **Cálculo:** 150.00 - 20% = 120.00. Frete (100 a 200) = 12.00. Total = 132.00.
* **Saída:** `Pedido código 1034 Valor total: R$ 132.00`

**Exemplo 2:**
* **Entrada:** Código: `2282` | Básico: `800.00` | Desconto: `10.0%`
* **Cálculo:** 800.00 - 10% = 720.00. Frete (>= 200) = 0.00. Total = 720.00.
* **Saída:** `Pedido código 2282 Valor total: R$ 720.00`

**Exemplo 3:**
* **Entrada:** Código: `1309` | Básico: `95.90` | Desconto: `0.0%`
* **Cálculo:** 95.90 - 0% = 95.90. Frete (< 100) = 20.00. Total = 115.90.
* **Saída:** `Pedido código 1309 Valor total: R$ 115.90`

## ▶️ Como Executar o Projeto

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git