# 🏦 Sistema Bancário Orientado a Objetos em Python

Projeto desenvolvido como parte do **Bootcamp Suzano – Python Developer #2** da **Digital Innovation One (DIO)**.  
Este sistema representa a terceira evolução do desafio bancário, aplicando **conceitos de Programação Orientada a Objetos (POO)**, **abstração**, **herança**, **encapsulamento** e **polimorfismo** para simular o funcionamento de um banco digital.

---

## 🧠 Sobre o Projeto

O **Sistema Bancário Orientado a Objetos** é uma evolução dos projetos anteriores, agora totalmente estruturado com **classes, objetos e relacionamentos entre entidades**.

O código simula operações bancárias reais, permitindo o gerenciamento de **clientes**, **contas correntes**, **transações (saques e depósitos)** e **histórico de movimentações**, tudo por meio do terminal.

### Principais Classes:
- 🧍‍♂️ **Cliente / Pessoa Física**
- 🏧 **Conta / Conta Corrente**
- 💸 **Transação / Saque / Depósito**
- 📜 **Histórico**

Cada classe desempenha um papel específico dentro do sistema, garantindo separação de responsabilidades e fácil manutenção do código.

---

## ⚙️ Funcionalidades

| Função | Descrição |
|--------|------------|
| **[d] Depositar** | Realiza depósitos em uma conta existente. |
| **[s] Sacar** | Permite saques respeitando limites diários e de valor. |
| **[e] Extrato** | Exibe o histórico completo de transações e o saldo atual. |
| **[nu] Novo Usuário** | Cadastra novos clientes com CPF, nome, data de nascimento e endereço. |
| **[nc] Nova Conta** | Cria uma conta vinculada a um cliente existente. |
| **[lc] Listar Contas** | Mostra todas as contas registradas com agência, número e titular. |
| **[q] Sair** | Encerra o sistema de forma segura. |

💡 **Validações Implementadas:**
- Bloqueia transações inválidas (saldo insuficiente, valores negativos, etc).  
- Impede duplicação de CPF.  
- Limita o número de saques e o valor máximo por operação.  
- Exige que uma conta só possa ser criada para clientes cadastrados.

---

## 🧩 Conceitos Aplicados

Durante o desenvolvimento, foram aplicados e consolidados os seguintes conceitos:

- **Programação Orientada a Objetos (POO)**  
- **Herança entre classes (`Cliente`, `PessoaFisica`, `Conta`, `ContaCorrente`)**  
- **Abstração e classes abstratas (`Transacao`)**  
- **Encapsulamento de atributos e métodos (`_saldo`, `_cliente`, `_historico`)**  
- **Composição de classes (`Conta` contém `Historico`)**  
- **Listas e dicionários para armazenamento dinâmico de dados**  
- **Uso de métodos de classe e propriedades (`@classmethod`, `@property`)**  
- **Modularização e boas práticas de código limpo**

---

## 📚 Tecnologias Utilizadas

- 🐍 **Python 3.x**
- 💬 **Interação via terminal**
- ⚙️ **Programação Orientada a Objetos**
- 🧠 **Lógica de Programação e Estruturas de Dados**

---

## 🧠 Aprendizados

> “A Orientação a Objetos transforma lógica em sistemas organizados e escaláveis.”

Durante o projeto, foram reforçados aprendizados sobre:
- Estruturar sistemas com múltiplas classes e responsabilidades.  
- Aplicar herança e polimorfismo em contextos reais.  
- Criar relacionamentos entre objetos para simular entidades do mundo real.  
- Desenvolver sistemas bancários reutilizáveis e de fácil expansão.

---

## 🏅 Bootcamp

**Bootcamp:** 🧩 *Suzano – Python Developer #2*  
**Plataforma:** [Digital Innovation One (DIO)](https://web.dio.me)  
**Propósito:** Capacitar novos desenvolvedores Python para o mercado, com foco em **projetos práticos, POO** e **construção de portfólio profissional**.

---

## 👨‍💻 Autor

**Desenvolvido por:** Mr Marius  
💼 **GitHub:** [github.com/mr-marius](https://github.com/mr-marius)  
🎓 **Bootcamp:** Suzano – Python Developer #2 (DIO)

---

## 🪪 Licença

Este projeto está sob a **Licença MIT** — sinta-se livre para usar, modificar e compartilhar.

---

## 🌟 Inspiração

> _“Grandes desenvolvedores transformam ideias em sistemas — um objeto por vez.”_  
> — Bootcamp Suzano – Python Developer #2
