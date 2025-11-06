# Mini Mercado de Frutas

Projeto frontend de um mini mercado de frutas desenvolvido em **Vue.js** e estilizado com **TailwindCSS**.  
O objetivo é simular uma experiência de compra online de frutas, incluindo catálogo, carrinho e finalização de pedido.

> Observação: O backend em Laravel não foi integrado devido a um problema de CORS durante os testes locais. Todos os pedidos e autenticações são simulados no frontend.

---

## Tecnologias Utilizadas

- **Frontend:** Vue.js 
- **Estilo:** TailwindCSS
- **Requisições HTTP:** Axios (simulado)

---

## Funcionalidades Implementadas

### Catálogo de Frutas
- Listagem de frutas com imagem, descrição e preço.
- Adição de frutas ao carrinho.
- Botão "Mostrar mais frutas" para carregar mais itens.

### Carrinho de Compras
- Visualização dos itens adicionados.
- Remoção individual ou limpeza completa do carrinho.
- Total do pedido calculado automaticamente.
- Finalização simulado.

###  Finalização de Pedido
- Formulário de pagamento com opção:
  - Carteira móvel (M-Pesa, Emola, M-Kesh)  
  - Pagamento bancário (Visa / MasterCard)  
- Validação básica dos campos.  
- Resposta simulada de sucesso ou erro.  

---

## Instalação e Execução Local

1. Clone o repositório e acesse a pasta do frontend:

```bash
git clone https://github.com/seu-usuario/mini-mercado.git
cd mini-mercado/frontend

# 2. Instale as dependências
npm install

# 3. Execute a aplicação
npm run serve

# 4. Abra no navegador em http://localhost:8080
