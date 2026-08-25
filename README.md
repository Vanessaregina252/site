# Vanessa Contabilidade

Site institucional responsivo para a Vanessa Contabilidade, especializado em profissionais da saúde.

## O que foi priorizado

- navegação simples e acessível em celular, tablet e desktop;
- carregamento leve, sem a foto profissional e sem mapas incorporados;
- botões diretos para WhatsApp, telefone, e-mail e Google;
- conteúdo organizado em seções e acordeões para reduzir a rolagem no celular;
- SEO, dados estruturados, favicon e imagem de compartilhamento;
- configuração pronta para GitHub e Vercel.

## Desenvolvimento local

Requisitos: Node.js 20.9 ou superior.

```bash
npm install
npm run dev
```

O terminal informará o endereço local do projeto.

## Publicação com GitHub e Vercel

1. Crie um repositório no GitHub e envie todos os arquivos deste projeto.
2. Na Vercel, escolha **Add New > Project** e importe o repositório.
3. A configuração de compilação será lida automaticamente de `vercel.json`.
4. Em **Settings > Environment Variables**, crie `NEXT_PUBLIC_SITE_URL` com a URL final do site, por exemplo `https://seudominio.com.br`.
5. Faça o deploy. Os próximos envios ao branch principal serão publicados automaticamente.

Para testar a mesma compilação usada na Vercel:

```bash
npm run build:vercel
```

## Onde atualizar informações

- Conteúdo, contatos, serviços e unidades: `app/page.tsx`
- Cores, tipografia e responsividade: `app/globals.css`
- Título, descrição, SEO e redes sociais: `app/layout.tsx`
- Logotipo e imagem de compartilhamento: `public/`

## Contatos atualmente configurados

- Telefone e WhatsApp: `(21) 97386-8126`
- E-mail: `vanessacontabilidade@outlook.com`

Antes de publicar, confira se os endereços, horários, credenciais e canais de contato continuam atualizados.
