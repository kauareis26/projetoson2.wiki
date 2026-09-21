```mermaid
classDiagram
    direction RL

    class Cliente {
        - String nome
        - Double dinheiroNaCarteira
    }

    class Atendente {
        - String nome
        - String idFuncionario
    }

    class Pedido {
        - String data
        - String status
        - Double valorTotal
    }

    class Produto {
        - String nome
        - Double preco
    }

    class ItemPedido {
        - Integer quantidade
        - Double subtotal
    }

    class Pagamento {
        - Double valor
        - String metodo
    }

    class CaixaLanchonete {
        - Double saldoAtual
    }

    Cliente "1" --> "0..*" Pedido : realiza >
    Atendente "1" --> "0..*" Pedido : registra >
    ItemPedido "0..*" --> "1" Produto : refere-se a >
    CaixaLanchonete "1" --> "0..*" Pagamento : recebe >

    Pedido "1" *-- "1..*" ItemPedido : contém >
    Pedido "1" *-- "1" Pagamento : possui >
```