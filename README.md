# ControleEstoque
Tentei me basear na empresa que eu trabalho hoje para montar esse código.

# Sistema simples de controle de estoque

estoque = {}

def adicionar_produto(nome, quantidade):
    if nome in estoque:
        estoque[nome] += quantidade
    else:
        estoque[nome] = quantidade
    print(f"{nome} adicionado. Quantidade atual: {estoque[nome]}")

def remover_produto(nome, quantidade):
    if nome in estoque and estoque[nome] >= quantidade:
        estoque[nome] -= quantidade
        print(f"{quantidade} unidades de {nome} removidas.")
    else:
        print("Produto não encontrado ou quantidade insuficiente.")

def ver_estoque():
    print("\nEstoque atual:")
    for produto, qtd in estoque.items():
        print(f"{produto}: {qtd}")

# Exemplo de uso
adicionar_produto("Parafuso", 50)
adicionar_produto("Martelo", 10)
remover_produto("Parafuso", 5)
ver_estoque()
