# Lab 02 – Antivírus × EDR: assinatura × comportamento

**Curso:** Cibersegurança: princípios, riscos e pensamento de segurança (Alura)
**Tema:** detecção por assinatura × detecção por comportamento (ransomware simulado)
**Status:** ✅ concluído

## Cenário

Uma pessoa funcionária de uma loja de sucos cai num **phishing** e executa um arquivo malicioso: o `tranca-loja.py`, um **ransomware simulado** que embaralha os arquivos da empresa e deixa um bilhete de resgate.

**Pergunta do lab:** se o treinamento contra engenharia social falhar e o malware for executado, que outra camada de defesa ainda protege a máquina?

> ⚠️ Ambiente 100% simulado: o "ransomware" atua só sobre arquivos fictícios **dentro de um contêiner Docker**. Nada no computador real é afetado.

## Ambiente

- Docker Desktop + `docker compose` (imagem construída localmente)
- Simulador web em `localhost:8080`
- Proteções: **Antivírus (assinatura)** e **EDR (comportamento)**

```powershell
docker compose up -d --build     # constrói a imagem e sobe o lab
docker ps                        # confere se o contêiner está "Up"
docker compose down --rmi local  # desliga e apaga a imagem
```

> O código do simulador é material do curso e não está neste repositório: aqui ficam só meus testes, prints e conclusões.

## Simulações

### 1. Sem nenhuma proteção

O malware roda livre: **10 de 10 arquivos** ficam com a extensão `.bloqueado` e aparece o `LEIA-ME.txt` com o pedido de resgate.

![Sem proteção](./img/01-sem-protecao.png)

### 2. Antivírus ligado (amostra original)

O antivírus calcula a **impressão digital (SHA-256)** do arquivo antes de ele rodar e encontra `9915f15a6772...` na base como `Ransom.TrancaLoja.A`. O programa **não é executado** e os 10 arquivos ficam intactos.

![Antivírus bloqueia](./img/02-antivirus-bloqueia.png)

### 3. Antivírus ligado + amostra alterada (evasão)

Mudei **uma linha** do código (o valor do resgate para "5 bitcoins") e salvei. O hash mudou para `57dd52b6d573...`, que **não está na base**. O antivírus libera o programa e os **10 arquivos são bloqueados**.

Ou seja: o malware é o mesmo, mas a "digital" é nova, e o antivírus clássico não o reconhece.

![Antivírus evadido](./img/03-antivirus-evadido.png)

### 4. Antivírus + EDR ligados (amostra alterada)

O antivírus libera de novo, mas o **EDR** observa o que o processo faz:

```
ALERTA EDR-01 · Alteração em massa de arquivos: o processo 1430
(tranca-loja.py) alterou 4 arquivos em 1.6 s. Processo encerrado.
6 arquivos da loja continuam intactos.
```

O EDR **não impede o início** da execução, mas detecta o comportamento anômalo e **interrompe o ataque no meio**, reduzindo o estrago: **4 arquivos bloqueados e 6 intactos**.

![EDR interrompe](./img/04-edr-interrompe.png)

## Resultados

| Cenário | Proteção | Resultado |
|---|---|---|
| 1 | Nenhuma | 0/10 intactos |
| 2 | Antivírus (hash conhecido) | 10/10 intactos, execução bloqueada |
| 3 | Antivírus (hash alterado) | 0/10 intactos, evasão |
| 4 | Antivírus + EDR | 6/10 intactos, processo encerrado |

## O que aprendi

- **Antivírus por assinatura** compara o hash do arquivo com uma lista de malwares conhecidos. Basta alterar 1 caractere que o hash muda e a variante passa.
- **EDR** não olha o "rosto", olha o **comportamento**: muitos arquivos alterados em pouco tempo, conexões e processos anômalos.
- O antivírus age **antes** de rodar; o EDR age **enquanto** roda, então pode haver um estrago inicial.
- As duas proteções **se complementam**: o antivírus é rápido e preciso com o que já é conhecido, e o EDR pega o novo e o modificado.
- Antivírus modernos (como o Microsoft Defender) também analisam comportamento. Este lab simula um antivírus **clássico**.
- ⚠️ **Credencial válida não dispara nenhum dos dois:** um atacante que entra com usuário e senha legítimos não gera arquivo malicioso nem comportamento "estranho".

## Ligação com SOC

O alerta `EDR-01` é exatamente o tipo de evento que um **analista N1** recebe para triagem: identificar o processo (`PID 1430`, `tranca-loja.py`), o impacto (4 arquivos alterados) e a ação tomada (processo encerrado). A partir daí, segue a investigação e a resposta.

## Inglês do lab

- **Signature** – assinatura
- **Hash / fingerprint** – impressão digital
- **Evasion** – evasão
- **Behavior-based detection** – detecção por comportamento
- **EDR (Endpoint Detection and Response)** – detecção e resposta em endpoints
- **Ransom note** – bilhete de resgate

## Referências
- Curso Alura: Cibersegurança: princípios, riscos e pensamento de segurança (Aula 2 – laboratório)
