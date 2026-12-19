# Site da Mônaco Ambientes

Site institucional da Mônaco Ambientes (marcenaria planejada em Juiz de Fora, MG).
É um site estático: não tem banco de dados nem etapa de build. Basta publicar os arquivos como estão.

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro: páginas, estilos e scripts |
| `img/` | Fotos dos projetos e a logo, já otimizadas (WebP) |
| `favicon.png` | Ícone que aparece na aba do navegador |

As páginas (Início, A Mônaco, Ambientes, Acompanhe seu pedido, Faça seu projeto e Política de privacidade)
ficam todas dentro do `index.html` e são trocadas pelo endereço com `#`, por exemplo `seudominio.com.br/#ambientes`.

## Como colocar no ar na Vercel

1. Entre em [vercel.com](https://vercel.com) com a conta que vai hospedar o site.
2. Crie um projeto novo importando este repositório do GitHub.
3. Em "Framework Preset", escolha **Other**. Deixe os campos de build vazios.
4. Clique em **Deploy**. Em cerca de um minuto o site fica disponível num endereço `.vercel.app`.
5. No projeto, abra **Settings → Domains**, adicione o domínio da Mônaco e siga as instruções de DNS
   que a própria Vercel mostra. Esses registros são criados no painel onde o domínio foi registrado.

Observação: a Vercel considera uso comercial o site de uma empresa, e o plano gratuito (Hobby) é só para
uso pessoal. Para um site de empresa, o plano indicado por eles é o Pro.

Depois de publicado, cada alteração enviada para este repositório atualiza o site sozinha.

## Como alterar os dados de contato

Abra o `index.html` e procure por `CONFIGURAÇÃO`. O bloco é este:

```js
const CONFIG = {
  empresa: "Mônaco Ambientes",
  whatsapp: "(32) 99199-6819",
  endereco: "",
  instagram: "monacoambientes",
  cnpj: "44.732.834/0001-67"
};
```

- O WhatsApp informado aqui é usado no botão final do formulário, no "Acompanhe seu pedido" e no rodapé.
- O campo `endereco` está vazio. Quando houver endereço definitivo, é só escrever entre as aspas
  que ele aparece no rodapé.

## Como funciona o formulário "Faça seu projeto"

- O cliente responde uma pergunta por tela. Na última, o botão **Finalizar e entrar em contato pelo WhatsApp**
  abre a conversa com a Mônaco já com a mensagem pronta.
- O site não guarda as respostas em nenhum lugar. A mensagem só chega quando o cliente toca em enviar no WhatsApp.
- Fotos e plantas não são enviadas pelo site. O formulário avisa o cliente para anexá-las na conversa.
- As perguntas ficam na lista `STEPS`, dentro do `index.html`. Para mudar um texto ou uma opção, edite essa lista.

## Como adicionar fotos

1. Salve cada foto em duas versões WebP dentro de `img/`:
   a grande (até 1800 px no lado maior) e a pequena, com `-s` no nome (até 720 px).
   Exemplo: `f51.webp` e `f51-s.webp`.
2. No `index.html`:
   - para a galeria "Inspire-se" da página inicial, acrescente uma linha na lista `GALERIA`, como `["f51","Cozinha"]`;
   - para um ambiente, acrescente o nome da foto na lista `fotos` desse ambiente, em `AMBIENTES`.

## Pendências conhecidas

- Endereço da empresa (campo preparado, ainda vazio).
- Política de privacidade: o texto está no site e precisa da aprovação do responsável pela empresa.
