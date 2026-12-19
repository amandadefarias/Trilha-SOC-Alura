# Lab 03 – MITRE ATT&CK: mapeando o ataque ao Colonial Pipeline

**Curso:** Cibersegurança: princípios, riscos e pensamento de segurança (Alura)
**Tema:** traduzir o relato de um incidente real em técnicas do MITRE ATT&CK
**Status:** ✅ concluído

## Cenário

Em maio de 2021, o grupo de ransomware **DarkSide** atacou a Colonial Pipeline, que opera o maior oleoduto de combustível dos EUA. A entrada foi por uma **conta de VPN antiga, sem uso e sem MFA**, cuja senha tinha vazado. Os atacantes compactaram e levaram cerca de **100 GB de dados**, criptografaram os sistemas de TI, apagaram as cópias de sombra e cobraram **75 bitcoins** de resgate. A empresa parou o oleoduto por precaução.

**Pergunta do lab:** quais técnicas do ATT&CK aparecem nesse relato, e em quais táticas?

## Ambiente

- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) v5.3.2 (gratuito, roda no navegador)
- Matriz **Enterprise ATT&CK v20**

Para abrir a minha camada: **Open Existing Layer → Upload from local** → [`mapeamento-colonial-pipeline.json`](./mapeamento-colonial-pipeline.json)

## Mapeamento

| Fato do relato | Técnica | Tática |
|---|---|---|
| Senha vazada de uma conta de VPN sem uso | Valid Accounts (T1078) | Initial Access |
| VPN exposta, sem MFA | External Remote Services (T1133) | Initial Access |
| Dados compactados antes da saída | Archive Collected Data (T1560) | Collection |
| ~100 GB enviados para fora | Exfiltration Over Web Service (T1567), *hipótese* | Exfiltration |
| Sistemas criptografados | Data Encrypted for Impact (T1486) | Impact |
| Cópias de sombra apagadas | Inhibit System Recovery (T1490) | Impact |
| Resgate de 75 bitcoins | Financial Theft (T1657) | Impact |

![Camada no ATT&CK Navigator](./img/01-camada-navigator.png)

## Resultado

Na primeira tentativa, acertei **6 de 7** técnicas. Deixei passar a **T1560**, porque juntei "dados compactados" e "dados enviados para fora" num fato só. São duas etapas diferentes: **coletar** (Collection) e **exfiltrar** (Exfiltration). Corrigi a camada depois de comparar com o gabarito.

## O que aprendi

- **Cada fato do relato vira uma técnica.** Ler item por item evita juntar etapas diferentes.
- **Uma técnica pode estar em várias táticas.** A Valid Accounts serve para entrar (Initial Access), para continuar dentro (Persistence) e para ganhar privilégio (Privilege Escalation). O Navigator marca todas as ocorrências.
- **Evidência ≠ inferência.** O relato não diz por onde os dados saíram, por isso a T1567 fica marcada como hipótese.
- **Não se completa o mapa por suposição.** Discovery e Lateral Movement ficaram vazios porque não há detalhes públicos sobre essas etapas.
- ⚠️ **Credencial válida de novo:** como vi no lab 02, quem entra com usuário e senha legítimos não dispara antivírus nem EDR. Aqui foi exatamente assim que o ataque começou.

## Ligação com SOC

O ponto mais barato de defesa estava no **início da cadeia**: com **MFA na VPN** e com a desativação de contas sem uso, a T1078 e a T1133 teriam falhado e o resto do ataque não teria acontecido. No dia a dia, o analista usa o ATT&CK para descrever um incidente numa linguagem comum ao time e para ver onde faltam detecções.

## Inglês do lab

- **Valid Accounts** – contas válidas
- **Initial Access** – acesso inicial
- **Exfiltration** – exfiltração (roubo de dados para fora)
- **Inhibit System Recovery** – impedir a recuperação do sistema
- **Shadow copies** – cópias de sombra
- **Layer** – camada

## Referências
- Curso Alura: Cibersegurança: princípios, riscos e pensamento de segurança (Aula 3 – laboratório)
