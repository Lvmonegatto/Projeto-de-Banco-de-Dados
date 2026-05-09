# 🚌 Sistema de Gerenciamento de Transporte Público

Projeto de modelagem e implementação de banco de dados desenvolvido com foco em gerenciamento de transporte público, utilizando modelagem Entidade-Relacionamento (ER), transformação para modelo relacional e consultas SQL.

O sistema foi criado com o objetivo de auxiliar no controle de:

- Rotas
- Veículos
- Motoristas
- Passageiros
- Viagens
- Bilhetes
- Pontos de parada

---

## 📌 Sobre o Projeto

A proposta do projeto surgiu a partir da necessidade de melhorar a gestão do transporte público, considerando problemas frequentes como:

- Atrasos
- Superlotação
- Dificuldade no acompanhamento de horários
- Organização das rotas

O sistema permite armazenar e relacionar informações importantes para otimizar o planejamento operacional do transporte coletivo. :contentReference[oaicite:0]{index=0}

---

## 🎯 Objetivos do Projeto

- Melhorar o gerenciamento de viagens
- Controlar lotação dos veículos
- Organizar rotas e horários
- Gerenciar passageiros e bilhetes
- Estruturar um banco de dados normalizado
- Aplicar conceitos de modelagem ER e SQL

---

## 🛠️ Tecnologias Utilizadas

- SQL
- Modelagem ER
- Modelo Relacional
- Banco de Dados Relacional
- Draw.io / Ferramenta de modelagem

---

## 📂 Estrutura do Projeto

```txt
projeto/
│
├── Modelo ER.png
├── Modelo Relacional.png
├── tables.sql
├── inserts.sql
├── 1- Consulta.sql
├── 2- Consulta.sql
├── 3- Consulta.sql
├── Relatório banco de dados.pdf
│
└── README.md
```

---

## 🧩 Modelagem do Banco

### Modelo Entidade-Relacionamento (ER)

O projeto possui entidades como:

- Veículo
- Motorista
- Passageiro
- Viagem
- Bilhete
- Rota
- Paradas

Além de relacionamentos entre:
- Locomoção
- Passagem
- Trajeto
- Pontos de parada

---

## 🔄 Transformação ER → Relacional

Durante o desenvolvimento foram aplicadas transformações importantes do modelo conceitual para o modelo relacional. :contentReference[oaicite:1]{index=1}

### Exemplos:

### 🚍 Especialização de Veículos
A especialização:
- Trem
- Metrô
- Ônibus

foi substituída pelo atributo:

```sql
tipo_veiculo
```

---

### 📞 Atributo Multivalorado
O atributo:

```sql
telefone
```

foi transformado em uma tabela separada:

```sql
telefones
```

---

### 📍 Atributo Composto
O atributo:

```sql
localizacao
```

foi desmembrado em:
- Rua
- Número
- Bairro
- Cidade

---

## 🧠 Conceitos Trabalhados

Durante o projeto foram aplicados conceitos como:

- Modelagem Conceitual
- Modelo Entidade-Relacionamento
- Modelo Relacional
- Chaves Primárias e Estrangeiras
- Cardinalidade
- Especialização e Generalização
- Normalização
- SQL
- Consultas complexas
- Relacionamentos N:N

---

## 📊 Consultas SQL Desenvolvidas

### 🚍 Consulta 1 — Veículos e Motoristas
Lista:
- veículos cadastrados
- motoristas responsáveis
- tipos de veículos

Objetivo:
- auxiliar na gestão operacional da frota.

---

### 👥 Consulta 2 — Demanda de Viagens
Mostra:
- quantidade de passageiros por viagem
- informações da rota

Objetivo:
- analisar demanda e otimizar transportes.

---

### 📈 Consulta 3 — Análise de Passageiros
Exibe:
- passageiros
- quantidade de viagens
- média de valor dos bilhetes
- movimentação em uma data específica

Objetivo:
- identificar padrões de mobilidade e horários de pico.

---

## ▶️ Como Utilizar

### 1. Execute o script de criação das tabelas

```sql
tables.sql
```

### 2. Insira os dados iniciais

```sql
inserts.sql
```

### 3. Execute as consultas

```sql
1- Consulta.sql
2- Consulta.sql
3- Consulta.sql
```

---

## 📚 Estrutura Relacional

O banco contém tabelas como:

- veiculos
- motoristas
- passageiros
- viagens
- bilhetes
- rotas
- paradas
- telefones
- locomocoes
- passagens
- pontos_de_parada

---

## 🔒 Normalização

O projeto foi estruturado seguindo princípios de normalização para evitar:

- redundância de dados
- inconsistências
- problemas de atualização

As tabelas foram organizadas visando atender à **3ª Forma Normal (3FN)**.

---

## 👨‍💻 Autor

**Luciano Ventura Monegatto**  
Estudante de Ciência da Computação

---

## 📌 Melhorias Futuras

- Integração com sistema web
- Dashboard administrativo
- Controle em tempo real das viagens
- Geolocalização dos veículos
- API REST
- Sistema de autenticação
- Relatórios automáticos
- Monitoramento de lotação em tempo real
