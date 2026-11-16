# blazor-aula3-diogo

O `FormProduto` não adiciona o produto direto na lista porque ele não é dono dela: a lista pertence à página `Produtos.razor`, e o formulário só sabe coletar e validar os dados.
Quem adiciona é a página, no método `AdicionarProduto`, que guarda o produto na lista e repassa essa lista para a `TabelaProdutos` por `[Parameter]`.
A página fica sabendo porque passa um método ao parâmetro `OnProdutoValido` (um `EventCallback<Produto>`); quando o cadastro é válido, o formulário o invoca, entregando o produto, e depois se limpa.
Assim o mesmo formulário pode ser reaproveitado em outras telas (como Categorias), cada uma decidindo o que fazer com o dado.
