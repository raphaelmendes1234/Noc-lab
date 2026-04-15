# 📡 Monitoramento de Rede com Zabbix (ICMP / Ping)

## 📌 Descrição do Projeto

Este projeto demonstra a implementação de monitoramento de rede utilizando o **Zabbix**, com foco na verificação de disponibilidade e desempenho de hosts através de requisições ICMP (ping).

O objetivo foi simular um cenário real de monitoramento NOC, garantindo visibilidade sobre:

* Disponibilidade de serviços
* Latência de rede
* Perda de pacotes

---

## 🖥️ Ambiente Utilizado

* Zabbix Server
* Monitoramento via **Simple Check (sem agente)**
* Host externo: **Google DNS (8.8.8.8)**

---

## ⚙️ Etapas do Projeto

### 🖥️ 1. Configuração do Host

Foi realizado o cadastro de um host no Zabbix utilizando o IP público **8.8.8.8**, representando um endpoint externo confiável.

**Objetivo:**

* Validar conectividade com a internet
* Simular monitoramento de serviço externo

---

### ⚙️ 2. Criação do Item de Monitoramento

Foi criado um item do tipo **Simple Check**, utilizando a chave:

```
icmpping
```

**Configurações aplicadas:**

* Intervalo de coleta: 30 segundos
* Tipo: Simple Check
* Status: Enabled

**Diferencial:**
Não foi necessário instalar agente no host monitorado, tornando a solução mais simples e eficiente para testes de conectividade.

---

### 📊 3. Monitoramento de Métricas

Foram configurados gráficos para análise das seguintes métricas:

* 📶 Disponibilidade (UP/DOWN)
* 📉 Perda de pacotes (ICMP Loss)
* ⏱️ Tempo de resposta (latência)

**Análise:**

* Conexão estável
* Baixa variação de latência
* Ausência de perda de pacotes

---

### 🚨 4. Configuração de Triggers

Foram definidos alertas para monitoramento proativo:

* ❌ Host indisponível (ping falhou)
* ⚠️ Alta latência
* ⚠️ Perda de pacotes

Esses triggers permitem atuação rápida em cenários de falha.

---

### 📡 5. Validação da Coleta de Dados

Através da aba **Latest Data**, foi possível validar:

* Valor retornado: `1` (host disponível)
* Atualizações em tempo real
* Funcionamento correto do monitoramento

---

## 📸 Evidências do Projeto

### 📊 Gráficos de Monitoramento

![ICMP Monitoring](./images/icmp-monitoring.png)

### ⚙️ Configuração do Item

![Item Config](./images/item-config.png)

### 🖥️ Hosts Monitorados

![Hosts](./images/hosts.png)

### 📡 Coleta de Dados

![Latest Data](./images/latest-data.png)

---

## 🚀 Resultados Obtidos

* Monitoramento funcional sem uso de agente
* Visibilidade completa da conectividade de rede
* Implementação de alertas para falhas
* Coleta de dados em tempo real validada

---

## 💡 Aprendizados

* Configuração prática de monitoramento com Zabbix
* Uso de ICMP para validação de disponibilidade
* Criação de itens e triggers
* Análise de métricas de rede (latência e perda)

---

## 🛠️ Tecnologias Utilizadas

* Zabbix
* ICMP (Ping)
* Monitoramento de Rede
* Conceitos de NOC

---

## 📈 Próximos Passos

* Monitoramento com Zabbix Agent
* Criação de dashboards personalizados
* Integração com alertas (e-mail / Telegram)
* Monitoramento de serviços (HTTP, CPU, memória)

---

## 🌎 English Version (Summary)

This project demonstrates network monitoring using Zabbix with ICMP (ping) checks to validate host availability and performance.

Key features:

* Agentless monitoring (Simple Check)
* Latency and packet loss tracking
* Real-time data collection
* Alert triggers for downtime

---

## 👨‍💻 Autor

Raphael Mendes dos Santos
Foco em Monitoramento, Infraestrutura e NOC
