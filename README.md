# Linktree da Inove Jr.

A página oficial de links rápidos da Inove Jr., criada para centralizar os principais canais da organização na bio do Instagram e em outras redes sociais.

## Acesso (Deploy)

https://contato.inovejr.com.br/

## Tecnologias Utilizadas

- React
- Vite
- Tailwind CSS

## Como Executar Localmente

Pré-requisitos: Node.js e npm instalados.

```bash
git clone https://github.com/inove-jr/linktree.git
cd linktree
npm install
npm run dev
```

O Vite iniciará o servidor de desenvolvimento e exibirá o endereço local no terminal.

## Como Atualizar os Links

Os botões exibidos na página são gerados a partir do arquivo `src/data.json`. Cada item do array `redes_sociais` pode ser alterado, removido ou duplicado para adicionar um novo botão.

Exemplo de estrutura:

```json
{
  "id": 5,
  "plataforma": "instagram",
  "url": "https://www.instagram.com/inovejr/",
  "icone": "/instagram.png",
  "texto": "Instagram"
}
```

- Para editar um link, altere `url` e, se necessário, `texto` e `plataforma`.
- Para remover um botão, exclua o objeto correspondente dentro de `redes_sociais`.
- Para adicionar um botão, insira um novo objeto no array e use um `id` único.
- Para alterar ou adicionar ícones, coloque os arquivos de imagem na pasta `public/` e informe o nome ou caminho correspondente no campo `icone`, por exemplo: `/instagram.png`.

## Créditos

Desenvolvido pelo Setor de Projetos da Inove Jr.
