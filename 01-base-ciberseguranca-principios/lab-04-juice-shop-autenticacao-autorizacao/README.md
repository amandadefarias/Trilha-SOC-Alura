# Lab 04 – OWASP Juice Shop: autenticação × autorização (IDOR)

**Curso:** Cibersegurança: princípios, riscos e pensamento de segurança (Alura)
**Tema:** autenticação × autorização · Broken Access Control (IDOR)
**Dificuldade:** ⭐⭐
**Status:** ✅ resolvido

## Objetivo
Explorar duas falhas diferentes no Juice Shop e entender na prática que **estar autenticado não é o mesmo que estar autorizado**:
- **Parte A** – furar a **autenticação** e entrar como pessoa administradora.
- **Parte B** – furar a **autorização** e acessar o carrinho de outra pessoa (IDOR).

## Ambiente
- Docker rodando o Juice Shop localmente
- Navegador (Chrome) com DevTools

```bash
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
docker ps
```

Acesso: `http://localhost:3000`

---

## Parte A – Falha de autenticação (login de admin)

### Passo a passo
1. Naveguei pela loja como pessoa atacante, sem usuário nem senha, procurando pistas.
2. Abri um produto e, em **Reviews**, o e-mail de quem comentou estava exposto. Encontrei o **`admin@juice-sh.op`** — o "admin" sugere conta de pessoa administradora.
3. Com o e-mail em mãos (e sem a senha), testei senhas óbvias: `admin`, `root`, `123456` — todas falharam.
4. **`admin123`** funcionou. Entrei como administradora **sem SQL Injection e sem trocar a senha**.

![E-mail do admin exposto nas reviews do produto](./img/01-review-email-admin-exposto.png)

Dois desafios resolvidos de uma vez: **Login Admin** e **Password Strength**.

![Desafios Login Admin e Password Strength resolvidos](./img/02-login-admin-senha-fraca.png)

### Por que funcionou
- **E-mail exposto** nas avaliações = material de **reconhecimento** (recon) entregue pela própria aplicação.
- **Senha fraca** numa conta de alto privilégio.
- **Sem MFA**: bastou e-mail + senha para entrar.

---

## Parte B – Falha de autorização (IDOR no carrinho)

Aqui a sessão era **legítima**: entrei como usuária comum. O problema não foi provar quem eu era, e sim o que eu conseguia acessar.

### Passo a passo
1. Loguei como usuária comum e confirmei que meu carrinho era o meu.
2. A loja identifica o carrinho por um número, o **`bid`** (basket id). Abri o **DevTools (F12) → Aplicação → Armazenamento da sessão (Session Storage)** e achei `bid = 6`.
3. Troquei o valor para **`bid = 5`** direto no Session Storage.
4. Recarreguei a página e caí no **carrinho de outra pessoa** (Eggfruit Juice + Raspberry Juice), que eu poderia até finalizar a compra.

![bid no Session Storage](./img/03-bid-session-storage.png)

![Carrinho de outra pessoa acessado — desafio View Basket resolvido](./img/04-carrinho-outra-pessoa-idor.png)

### Por que funcionou
- O **servidor não conferia o dono da cesta**: aceitava qualquer `bid` que o navegador mandasse.
- A validação ficava só no **cliente**, que é controlado por quem acessa.
- **Esconder o `bid` não é proteger**: ele não aparecia na tela, mas estava no Session Storage.

> **MFA resolveria?** Não. MFA é controle de **autenticação**, e aqui o problema é de **autorização**. Mesmo com MFA, uma pessoa logada continuaria vendo dados de outra.

## IDOR (Insecure Direct Object Reference)
**Referência direta insegura a objeto**: a aplicação usa um identificador (o `bid`) para apontar um objeto e **não verifica se aquele objeto é seu**. Trocando o identificador, acesso o objeto de outra pessoa. É um tipo de **Broken Access Control** (controle de acesso quebrado). A autenticação funcionou; a **autorização** é que falhou.

## Aprendizados
- **Autenticado ≠ autorizado**: *quem é você* é diferente de *o que você pode acessar*.
- **Nada que vem do cliente é confiável**: Session Storage, cookies e campos ocultos são controlados por quem acessa.
- **A correção do IDOR é no servidor**: conferir a posse **a cada pedido** ("essa cesta é mesmo dessa sessão?").
- **Senha fraca + e-mail exposto + sem MFA** derrubam a autenticação sem precisar de ataque sofisticado.

## Ligação com SOC
As duas invasões deixam rastro para o analista N1 investigar:
- **Parte A** – várias tentativas de login falhando na mesma conta (sinal de **força bruta**), seguidas de um sucesso.
- **Parte B** – uma mesma sessão acessando recursos (`bid`) que não são dela: **anomalia de acesso**, típica de Broken Access Control.

## Inglês do lab
- **Authentication** – autenticação (quem é você)
- **Authorization** – autorização (o que você pode acessar)
- **Broken Access Control** – controle de acesso quebrado
- **IDOR (Insecure Direct Object Reference)** – referência direta insegura a objeto
- **Session Storage** – armazenamento de sessão
- **Basket / Cart** – cesta / carrinho

## Referências
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- Curso Alura: Cibersegurança: princípios, riscos e pensamento de segurança (Aula 4 – laboratório)
