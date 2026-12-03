# meraki. velas artesanais

Visual claro: fundo branco, verde-floresta como cor da marca, header de vidro (blur) fixo, logo gigante no hero e grade de produtos minimalista.

Loja virtual de velas da marca **meraki.**, em um único arquivo estático (`index.html`) com o logo em `assets/logo.png` e as fotos em `img/`.

As fotos foram geradas com IA (Figma) e o "meraki." foi aplicado nos rótulos depois. Para usar fotos reais dos produtos, basta substituir os arquivos em `img/` mantendo os mesmos nomes (produtos em 3:4, hero em 16:9, presente em 4:3).

## O que tem

- Hero com o wordmark dourado e um trio de velas acesas (ilustrações SVG com chama animada)
- Coleção com 10 fragrâncias e 2 kits: filtro por família olfativa, busca por nota, ordenação
- Detalhes do produto com pirâmide olfativa (saída, coração, fundo), tamanho 180 g ou 300 g e quantidade
- Sacola lateral: quantidade, remover, barra de frete grátis (R$ 250), embalagem para presente com mensagem, cupom `MERAKI10`
- Checkout de demonstração: dados de entrega com validação e máscara de CEP, PAC ou SEDEX, Pix ou cartão, tela de confirmação
- Seções Presentes, Sobre o nome, Cuidados com a vela, Dúvidas, newsletter e rodapé
- Sacola salva no navegador (`localStorage`), menu mobile, animações respeitando `prefers-reduced-motion`

Produtos, preços e contatos são de exemplo. Nenhum pagamento é processado.

## Como abrir

```bash
python3 -m http.server 8080
```

Depois acesse http://localhost:8080.
