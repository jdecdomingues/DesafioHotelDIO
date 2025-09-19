# Sistema de Hospedagem para Hotel (Desafio DIO)

![CSharp](https://img.shields.io/badge/C%23-10.0-blue?logo=c-sharp)
![.NET](https://img.shields.io/badge/.NET-6.0-blueviolet?logo=dotnet)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-green)

Este projeto foi desenvolvido como parte de um Desafio de Projeto da plataforma **DIO (Digital Innovation One)**. O objetivo é demonstrar os conceitos fundamentais da Programação Orientada a Objetos (POO) através da criação de um sistema simples para gerenciar a reserva de uma suíte de hotel.

## 🚀 Funcionalidades

O sistema implementa as seguintes operações:

-   **Modelagem de Entidades**: Representa as entidades do sistema (`Pessoa`, `Suite`, `Reserva`) através de classes.
-   **Cadastro de Suíte**: Permite definir as características de uma suíte, como o tipo, capacidade máxima e valor da diária.
-   **Criação de Reserva**: Associa uma suíte e uma lista de hóspedes a uma reserva, definindo a quantidade de dias de estadia.
-   **Validação de Capacidade**: Garante que a quantidade de hóspedes não exceda a capacidade da suíte selecionada.
-   **Cálculo do Valor Total**:
    -   Calcula o valor da hospedagem com base no preço da diária e na quantidade de dias.
    -   Aplica um **desconto de 10%** automaticamente para reservas com 10 ou mais dias de duração.
-   **Exibição de Resumo**: Ao final da execução, exibe a quantidade de hóspedes e o valor total a ser pago.

## 🛠️ Tecnologias Utilizadas

-   **Linguagem**: C#
-   **Plataforma**: .NET 6.0
-   **Tipo de Projeto**: Console Application

## 📂 Estrutura do Projeto

O código-fonte está organizado de forma clara para separar as responsabilidades:

```
/DesafioHotelDIO
|
├── /Models
│   ├── Pessoa.cs       # Classe que representa um hóspede.
│   ├── Suite.cs        # Classe que representa a suíte do hotel.
│   └── Reserva.cs      # Classe que gerencia a lógica da reserva.
│
└── Program.cs          # Ponto de entrada da aplicação.
```

## ⚙️ Como Executar

Para rodar este projeto em sua máquina local, siga os passos abaixo. Você precisará ter o [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) instalado.

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/jdecdomingues/DesafioHotelDIO.git
    ```

2.  **Navegue até a pasta do projeto:**
    ```bash
    cd DesafioHotelDIO
    ```

3.  **Execute o comando para rodar a aplicação:**
    ```bash
    dotnet run
    ```

O resultado da simulação da reserva será exibido no seu terminal.
