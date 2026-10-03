# Achadinhos e ofertas

Vitrine de achadinhos do Mercado Livre: produtos bem avaliados e com bom custo-benefício, organizados por categoria, com uma busca que leva direto para o Mercado Livre.

> **Transparência:** os links participam do Programa de Afiliados do Mercado Livre. Quem compra por eles não paga nada a mais.

## O que tem

- **Carrosséis por categoria** (por exemplo "Dia das Mães"), cada produto com foto, preço antigo e preço atual, desconto, nota e número de avaliações, e o selo Full quando houver.
- **Busca:** o que a pessoa digita abre a busca do Mercado Livre já com o link de afiliado.
- **Ver mais:** cada categoria tem um atalho para a busca daquela categoria no Mercado Livre.
- **Um arquivo só:** tudo está no `index.html`, sem instalar nada.

## Como adicionar um produto

No `index.html`, procure a lista `minhaVitrine` e acrescente um item:

```js
{
  title: "Nome do produto",
  oldPrice: 199.90,          // preço antes do desconto
  price: 149.90,             // preço atual
  discount: "25% OFF",
  rating: 4.7,               // nota de 0 a 5
  reviews: 1200,             // número de avaliações
  image: "https://http2.mlstatic.com/...",
  link: "https://meli.la/...",   // link de afiliado do produto
  category: "Casa e cozinha",    // produtos com a mesma categoria ficam no mesmo carrossel
  isFull: true                   // mostra o selo Full
},
```

Os parâmetros de afiliado usados na busca e no "Ver mais" ficam em `SEUS_PARAMETROS_AFILIADO`, no mesmo arquivo.

## Ver no computador

Abra o `index.html` com dois cliques no navegador.

## Publicar de graça no GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e clique em **Save**.
3. Em um ou dois minutos a vitrine fica em https://josuenino33.github.io/achadinhos-e-ofertas/
