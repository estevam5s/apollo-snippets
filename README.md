<p align="center">
  <img src="images/logo.png" alt="Logo Apollo Snippets" width="128">
</p>

<h1 align="center">Apollo Snippets</h1>

<p align="center">Atalhos para Apollo Client e GraphQL em projetos React.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.3-0078D4"></a>
  <a href="https://github.com/estevam5s/apollo-snippets/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/apollo-snippets/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.22.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.apollo-snippets">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/apollo-snippets/issues">Problemas</a>
</p>

Digite um prefixo curto e ganhe a estrutura pronta de consultas, mutações, assinaturas e componentes do Apollo, em JavaScript React e TypeScript React.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Apollo Snippets** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.apollo-snippets
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/apollo-snippets/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.apollo-snippets) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em JavaScript React ou TypeScript React.
2. Digite um prefixo da lista, por exemplo `am`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **25 atalhos**.

### Principais

17 atalhos em JavaScript React, TypeScript React.

| Prefixo | O que insere |
|---|---|
| `am` | A simple react apollo mutation |
| `aq` | A simple react apollo query |
| `as` | A simple react apollo subscription |
| `amv` | A simple react apollo mutation with variables and form |
| `aq` | Apollo React Query Simple |
| `ap` | Apollo Provider |
| `aqf` | Apollo React Query Full |
| `amrf` | Apollo React Mutation Refetch |
| `amu` | Apollo React Mutation Update |
| `amuv` | Apollo React Mutation Update with variables |
| `amuvr` | Apollo React Mutation Update with variables and refetch |
| `amb` | Apollo React Mutation Button |
| `asm` | Apollo React State Mutation |
| `aqfm` | Apollo React Query Fetchmore |
| `aqfmb` | Apollo React Query Fetchmore Button |
| `aqfmbr` | Apollo React Query Fetchmore Button Refetch |
| `aqfmbrv` | Apollo React Query Fetchmore Button Refetch Variables |

### Js snippets

8 atalhos em JavaScript React, TypeScript React.

| Prefixo | O que insere |
|---|---|
| `iap` | Import Apollo Provider |
| `iaq` | Import Apollo Query |
| `iam` | Import Apollo Mutation |
| `iaqm` | Import Apollo Query & Mutation |
| `iac` | Import Apollo ApolloConsumer |
| `iap` | Import Apollo ApolloProvider |
| `iamq` | Import Apollo Mutation & Query |
| `iamqc` | Import Apollo Mutation & Query & ApolloConsumer |

### Exemplo

`amuvr` vira:

```jsx
<Mutation
  mutation={MUTATION_CONST}
  refetchQueries={[{ query: QUERY_CONST, variables: {  } }]}
  update={(cache, { data: { mutationName } }) => {
    const { queryName } = cache.readQuery({ query: QUERY_CONST, variables: {  } });
    cache.writeQuery({
      query: QUERY_CONST,
      variables: {  },
      data: { queryName: queryName.concat([mutationName]) }
    });
  }}
>
  {mutationName => (
   
  )}
</Mutation>
```

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/apollo-snippets.git
cd apollo-snippets
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension apollo-snippets-0.0.3.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.3 && git push origin v0.0.3`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/apollo-snippets/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

MIT, como declarado no `package.json`.
