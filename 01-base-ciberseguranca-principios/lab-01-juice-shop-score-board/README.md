# Lab 01 – OWASP Juice Shop: encontrando o Score Board

**Curso:** Cibersegurança: princípios, riscos e pensamento de segurança (Alura)
**Tema:** segurança por obscuridade
**Dificuldade:** ⭐ (1 estrela)
**Status:** ✅ resolvido

## Objetivo
Encontrar a página escondida de placar (**Score Board**) do OWASP Juice Shop, que não tem nenhum link visível na aplicação.

## O que é o OWASP Juice Shop
Uma loja online **vulnerável de propósito**, criada pela OWASP para treinar segurança de aplicações web. Ela tem desafios de vários níveis (XSS, Injection, Broken Access Control etc.).

## Ambiente
- Docker rodando o Juice Shop localmente
- Navegador (Chrome) com DevTools

```bash
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
docker ps
```

| Parte | Significado |
|---|---|
| `-d` | roda em segundo plano |
| `--name juice-shop` | dá um nome ao contêiner |
| `-p 127.0.0.1:3000:3000` | expõe a porta 3000 **só para acesso local** |
| `bkimminich/juice-shop` | imagem oficial |

> ⚠️ Sem o `127.0.0.1`, a loja vulnerável pode ficar acessível para outros dispositivos da rede.

Acesso: `http://localhost:3000`

![Juice Shop rodando localmente](./img/01-juice-shop-home.png)

## Passo a passo
1. Abri a loja em `localhost:3000` e não encontrei nenhum link para o placar no menu.
2. Abri o **DevTools** (F12) → aba **Sources**.
3. Abri o arquivo JavaScript principal da aplicação (`main.js`).
4. Pesquisei a palavra **`score`** dentro do arquivo.
5. Encontrei a rota **`score-board`**.
6. Testei a rota direto na URL:

```
http://localhost:3000/#/score-board
```

7. A página abriu e o desafio foi marcado como resolvido.

![Score Board encontrado](./img/02-score-board-encontrado.png)

## Por que funcionou
O Juice Shop é uma **SPA (Single Page Application)** em Angular. Todas as rotas ficam definidas no JavaScript que o navegador baixa. Ou seja: esconder o link do menu **não esconde a rota**. Qualquer pessoa pode ler o código do front-end.

## Aprendizados
- **Segurança por obscuridade não é controle**: o placar não tinha link e foi encontrado em minutos.
- **Proteção correta**: autenticação (quem é você) + autorização (o que você pode acessar), validadas no **servidor**.
- **Front-end é público**: tudo o que vai para o navegador pode ser lido por quem acessa.

## Ligação com SOC
Um analista vê esse tipo de comportamento nos logs como acessos a rotas "escondidas" ou não linkadas (ex.: `/admin`, `/debug`). É um sinal comum de **reconhecimento** (enumeração de rotas) antes de um ataque.

## Inglês do lab
- **Score Board** – placar
- **Hidden** – escondido
- **Route** – rota
- **Security through obscurity** – segurança por obscuridade
- **Challenge solved** – desafio resolvido

## Referências
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- Curso Alura: Cibersegurança: princípios, riscos e pensamento de segurança