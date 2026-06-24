# Projeto-final-cpp-Dercio-chipura

# Sistema de Gestão de Ginásio

Um sistema completo de linha de comando (CLI) desenvolvido em **C++ Estruturado** para gerir o fluxo de clientes, planos de subscrição, pagamentos e relatórios financeiros de um ginásio. O foco principal deste projeto é demonstrar a aplicação prática de estruturas de dados estáticas, manipulação de strings (`cstring`), lógica de datas e persistência de dados utilizando **ficheiros binários**.


 Funcionalidades

O sistema oferece um menu interativo com 11 operações principais:

1. **Gestão de Clientes:**
   * Cadastrar novos clientes com ID gerado e controlado automaticamente via ficheiro.
   * Listagem formatada em tabelas de todos os registos.
   * Busca flexível de clientes por número (ID) ou por partes do nome (case-insensitive).
   * Edição manual de dados cadastrais (Nome, Telefone, Email, Morada, Cidade e Idade).
   * Remoção manual de clientes com ajuste dinâmico do vetor.

2. **Controlo Financeiro e Planos:**
   * Suporte para 3 tipos de planos: **Mensal** (MT 1.500), **Trimestral** (MT 4.000) e **Anual** (MT 14.000).
   * Renovação e alteração de planos com recálculo automático de datas de vencimento.
   * Registo de pagamentos integrais ou parciais com cálculo automático de dívidas e trocos.
   * Histórico interno de até 20 pagamentos por cliente.

3. **Automação e Relatórios:**
   * Verificação em tempo real do estado financeiro (`Pago`, `Em_Dia`, `Atrasado` ou `INADIMPLENTE`).
   * **Remoção Automática:** Sistema inteligente que identifica e remove clientes com mais de 30 dias de atraso no pagamento.
   * **Relatório Geral:** Exibe o total acumulado em caixa (valores recebidos), total em dívida ativa e contagem exata do estado dos clientes.

---

## 💾 Persistência de Dados

O programa utiliza ficheiros binários (`.dat`) para garantir que nenhuma informação se perca ao fechar o sistema:
* **`ginasio.dat`:** Armazena o número total de clientes e o array completo com as estruturas `Cliente`.
* **`ginasio_id.dat`:** Guarda de forma isolada o próximo ID incremental disponível, evitando a duplicação ou perda de sincronismo nos identificadores após reinicializações ou remoções.

---

## 🛠️ Tecnologias e Conceitos Utilizados

* **Linguagem:** C++ (Padrão ISO)
* **Paradigma:** Programação Estruturada (Uso estrito de `structs`, funções e vetores, sem classes/POO).
* **Biblioteca `fstream`:** Manipulação de fluxos de ficheiros em modo binário (`ios::binary`).
* **Biblioteca `ctime`:** Captura e manipulação do tempo do sistema para controlo rigoroso de prazos e vencimentos.
* **Manipulação de Cadeias de Caracteres:** Uso de arrays de `char` clássicos e funções da `<cstring>` para otimizar o armazenamento binário direto.

---

## 📋 Estrutura de Dados Principal

O coração do sistema baseia-se em três estruturas alinhadas que organizam os dados de forma compacta:

```cpp
struct DataSimples {
    int dia, mes, ano;
};

struct Pagamento {
    DataSimples data;
    double valor;
    char descricao[50];
};

struct Cliente {
    int    numero; // ID Único
    char   nome[60];
    char   sexo;
    int    idade;
    char   telefone[20];
    char   email[60];
    char   morada[100];
    char   cidade[50];
    int    tipoPlano;
    double valorPlano;
    int    statusPago;
    double divida;
    DataSimples dataInscricao;
    DataSimples dataVencimento;
    Pagamento   historico[MAX_HIST];
    int    totalPagamentos;
};
