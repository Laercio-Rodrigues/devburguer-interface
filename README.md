# DevBurguer Interface

Loja online e painel administrativo de uma hamburgueria. Consome a [DevBurguer API](https://github.com/Laercio-Rodrigues/dev-burguer-api).

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![styled-components](https://img.shields.io/badge/styled--components-DB7093?style=flat-square&logo=styledcomponents&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

## Funcionalidades

**Loja**
- Página inicial com carrossel de categorias e de ofertas
- Cardápio filtrado por categoria
- Carrinho que continua salvo depois de fechar o navegador
- Checkout com cartão pelo **Stripe** e tela de pagamento concluído
- Cadastro e login com validação de formulário (React Hook Form + Yup) e avisos na tela (React Toastify)

**Painel administrativo (`/admin`)**
- Pedidos com filtro e troca de status: realizado, em preparação, pronto, a caminho e entregue
- Lista de produtos, cadastro e edição com upload de imagem e marcação de oferta

## Tecnologias

React 19 · Vite · React Router · Axios · styled-components · MUI · React Hook Form · Yup · Stripe Elements · Swiper · React Multi Carousel · React Toastify · Docker + Nginx

## Como rodar

Pré-requisitos: Node.js LTS e a [API](https://github.com/Laercio-Rodrigues/dev-burguer-api) rodando.

```bash
npm install
echo VITE_BASE_URL=http://localhost:3001 > .env
npm run dev               # http://localhost:5173
```

| Script | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Abre a versão de produção localmente |
| `npm run lint` | Roda o ESLint |

### Produção com Docker

O `Dockerfile` faz o build com Node e serve os arquivos com **Nginx**, que redireciona as rotas do React Router para o `index.html`.

```bash
docker build -t devburguer-interface .
docker run -p 8080:80 devburguer-interface   # http://localhost:8080
```

`VITE_BASE_URL` entra no build, então o `.env` precisa existir antes do `docker build`.

## Estrutura

```
src/
  containers/     páginas: Home, Menu, Cart, Checkout, CompletePayment, Login, Register e Admin/*
  components/     Header, Footer, carrosséis, cards, tabela, formulário do Stripe
  hooks/          contextos do carrinho e do usuário
  layouts/        layout da loja e layout do admin
  routes/         rotas da aplicação
  services/       cliente Axios com o token
  styles/         tema e estilos globais
  utils/          formatação de preço e data
```

---

Projeto desenvolvido na formação Full Stack da DevClub, por [Laércio Rodrigues](https://github.com/Laercio-Rodrigues) · [LinkedIn](https://www.linkedin.com/in/laerrciorodriguess)
