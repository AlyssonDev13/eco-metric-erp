# Eco-Metric ERP

Sistema de gestão com dois ambientes: um para **mercantis e hortifrútis**, outro para o **produtor rural**.

**[Ver o site](https://eco-metric-erp.vercel.app)**

![Página inicial do Eco-Metric](imagens/inicio.png)

> Esta é uma apresentação. O código fica em repositório privado. O sistema está em desenvolvimento e ainda não foi homologado para uso diário.

## O que ele faz

**Mercantil e hortifrúti**
- Produtos, fornecedores, compras e conferência do recebimento
- Estoque por lote e validade
- Vendas, com reserva de estoque
- Tarefas e obrigações da equipe, pelo celular

**Produtor rural**
- Propriedades e talhões desenhados no mapa
- Safras, insumos, custos e colheita
- Máquinas e manutenção
- Registro no campo sem internet, com envio quando a conexão volta

![As duas áreas do sistema](imagens/solucoes.png)

## Como foi construído

| Parte | Tecnologia |
|---|---|
| Telas | React 19, Vite, instalável no celular (PWA) |
| Banco e acesso | Supabase: PostgreSQL, autenticação e regras de acesso por linha (RLS) |
| Mapas | Leaflet |
| Publicação | Vercel, com validação automática no GitHub Actions |

**Decisões que valem destacar**

- **Várias empresas no mesmo sistema.** Cada registro pertence a uma empresa e a uma unidade, e quem decide o acesso é o banco, não a tela.
- **Estoque como livro-razão.** Ninguém edita o saldo. Entradas, saídas e ajustes viram movimentos, e o saldo é a soma deles.
- **Pedido repetido não duplica.** Se a conexão cair e o envio se repetir, o movimento conta uma vez só.

![Tela de entrada, com a escolha do ambiente](imagens/entrada.png)
