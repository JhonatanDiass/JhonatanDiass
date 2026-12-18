<div align="center">

<img src="assets/ops-lab.svg" width="100%" alt="Jhonatan Dias | Ops Lab: incidentes simulados NOC-01, NOC-02 e SOC-01." />

[![Abrir laboratório interativo](https://img.shields.io/badge/ABRIR_LABORATÓRIO-1B6E58?style=for-the-badge&logo=gnubash&logoColor=white)](https://htmlpreview.github.io/?https://github.com/JhonatanDiass/JhonatanDiass/blob/main/docs/index.html)
[![Ver código](https://img.shields.io/badge/CÓDIGO_FONTE-233C54?style=for-the-badge&logo=github&logoColor=white)](docs/index.html)

Simulador de incidentes • Terminal funcional • Diagnóstico com feedback

<sub>O botão abre uma prévia HTML de terceiros. Todo o laboratório usa dados fictícios e funciona localmente, sem credenciais ou comandos de sistema.</sub>

</div>

## `$ whoami`

Sou **Jhonatan do Nascimento Dias**, analista de sistemas com atuação em infraestrutura e segurança de TI e estudante de Sistemas de Informação na UNESC. Tenho interesse em integrar operações de redes, segurança defensiva e automação.

Minha rotina envolve diagnosticar conectividade, investigar falhas de VPN e DNS, administrar identidades e acompanhar alertas em ambientes distribuídos.

## `$ select-case`

**Experimente investigar um incidente aqui mesmo no GitHub.** Abra um caso, consulte as evidências e formule sua hipótese antes de revelar a análise.

<details>
<summary><b>🌐 NOC-01 · Queda de WAN</b> — Uma unidade perdeu acesso externo</summary>

A rede local continua ativa, mas o monitoramento está sinalizando indisponibilidade do link primário.

<details>
<summary><code>ping gateway</code> — Testar conectividade local</summary>

```text
4/4 respostas | perda 0%
Gateway LAN acessível.
```

</details>
<details>
<summary><code>traceroute</code> — Investigar o caminho externo</summary>

```text
1  192.0.2.1  1 ms
2  * * *
```

</details>
<details>
<summary><code>show interfaces</code> — Verificar interfaces</summary>

```text
LAN          UP
WAN_PRIMARY  DOWN
WAN_BACKUP   UP
```

</details>
<details>
<summary><b>Revelar análise</b></summary>

**Hipótese mais provável:** indisponibilidade do enlace WAN primário. A LAN está acessível e a interface externa está DOWN.

Próximos passos: verificar o meio físico e a operadora, validar a rota de contingência e acompanhar a recuperação. A causa exata do enlace depende de investigação adicional.

</details>

</details>

<details>
<summary><b>🔎 NOC-02 · DNS sem resposta</b> — Aplicações não abrem por nome</summary>

O link está disponível. Os usuários conseguem alcançar destinos por IP, mas não por hostname.

<details>
<summary><code>ping IP</code> — Testar conectividade</summary>

```text
4/4 respostas | perda 0%
```

</details>
<details>
<summary><code>nslookup</code> — Consultar o resolver</summary>

```text
app.example.test
DNS request timed out
```

</details>
<details>
<summary><code>show logs</code> — Verificar serviço</summary>

```text
[resolver] service stopped
[monitor] DNS query timeout
```

</details>
<details>
<summary><b>Revelar análise</b></summary>

**Hipótese mais provável:** serviço de resolução DNS indisponível. Investigar os logs do resolver, identificar a dependência afetada, restaurar o serviço de forma controlada e validar a resolução.

</details>
</details>

<details>
<summary><b>🛡️ SOC-01 · Autenticação anômala</b> — Alertas de falhas de logon</summary>

O SIEM registrou falhas repetidas de autenticação. A triagem precisa determinar o padrão e se existe evidência de acesso bem-sucedido.

<details>
<summary><code>get-event 4625</code> — Consultar falhas</summary>

```text
18 falhas em 5 minutos
3 contas de laboratório
Origem simulada: 198.51.100.25
```

</details>
<details>
<summary><code>correlate events</code> — Identificar padrão</summary>

```text
Mesma origem → múltiplas contas
Janela temporal → 5 minutos
```

</details>
<details>
<summary><code>get-event 4624</code> — Procurar logons bem-sucedidos</summary>

```text
Eventos correlacionados: 0
```

</details>
<details>
<summary><b>Revelar análise</b></summary>

**Hipótese:** atividade suspeita compatível com password spraying. Não há confirmação de comprometimento. Correlacionar outros sinais, preservar evidências e avaliar contenção pelo procedimento autorizado.

</details>
</details>

> Cenários demonstrativos. Nenhum endereço, usuário ou evento pertence à infraestrutura de produção.

## `$ cat ~/experience`

<details open>
<summary><b>Redes e firewall</b></summary>

![pfSense](https://img.shields.io/badge/pfSense-1D4957?style=flat-square&logo=pfsense&logoColor=white) ![UniFi](https://img.shields.io/badge/UniFi-1D4957?style=flat-square&logo=ubiquiti&logoColor=white) ![VPN](https://img.shields.io/badge/VPN-243B50?style=flat-square) ![VLAN](https://img.shields.io/badge/VLAN-243B50?style=flat-square) ![DNS](https://img.shields.io/badge/DNS-243B50?style=flat-square)

Diagnóstico de conectividade, rotas, segmentação, regras de acesso e VPN.

</details>
<details>
<summary><b>Segurança e identidade</b></summary>

![Active Directory](https://img.shields.io/badge/Active_Directory-154C45?style=flat-square) ![GPO](https://img.shields.io/badge/Group_Policy-154C45?style=flat-square) ![Windows Server](https://img.shields.io/badge/Windows_Server-243B50?style=flat-square)

Administração de usuários e computadores, revisão de políticas de grupo e organização de permissões.

</details>
<details>
<summary><b>Automação e operações</b></summary>

![PowerShell](https://img.shields.io/badge/PowerShell-1D4957?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-1D4957?style=flat-square&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-243B50?style=flat-square&logo=docker&logoColor=white)

Automação de tarefas administrativas, inventário e apoio à operação de serviços.

</details>
<details>
<summary><b>Observabilidade e atendimento</b></summary>

![Zabbix](https://img.shields.io/badge/Zabbix-154C45?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-154C45?style=flat-square&logo=grafana&logoColor=white) ![GLPI](https://img.shields.io/badge/GLPI-243B50?style=flat-square)

Monitoramento de disponibilidade, análise de alertas, correlação de falhas e triagem de chamados.

</details>

## `$ ls ~/projects`

<img src="assets/geonoc-architecture.svg" width="100%" alt="GeoNOC: Zabbix, correlação de ocorrências, Grafana e GLPI." />

**GeoNOC | Proposta de TCC** — Investigar como correlacionar região, operadora e histórico de alertas para acelerar a identificação de falhas compartilhadas.

<details>
<summary><b>Ver exemplo de correlação em PowerShell</b></summary>

```powershell
$links = @'
Loja,Regiao,Operadora,Estado
01,Norte,A,OFF
02,Norte,A,OFF
03,Norte,B,ON
04,Sul,A,OFF
'@ | ConvertFrom-Csv

$links | Where-Object Estado -eq 'OFF' |
    Group-Object Regiao,Operadora | ForEach-Object {
        $lojas = $_.Group.Loja | Sort-Object -Unique
        if (@($lojas).Count -ge 2) {
            [pscustomobject]@{
                Regiao    = $_.Group[0].Regiao
                Operadora = $_.Group[0].Operadora
                Lojas     = $lojas -join ', '
            }
        }
    }
```

Retorno esperado: duas unidades distintas da região Norte com a mesma operadora. Esse agrupamento ajuda a priorizar a investigação sem atribuir automaticamente a causa.

</details>

## `$ tail -f ~/learning.log`

- **SOC / SIEM** — aprofundando análise de logs e triagem de alertas; laboratório Wazuh planejado.
- **NetOps** — aprofundando automação, configuração reproduzível e observabilidade.
- **Resposta a incidentes** — praticando identificação, preservação de evidências e contenção.

<div align="center">

[![Repositórios](https://img.shields.io/badge/GITHUB-Repositórios-233C54?style=flat-square&logo=github)](https://github.com/JhonatanDiass?tab=repositories)
[![Estrelas](https://img.shields.io/github/stars/JhonatanDiass?label=Estrelas&style=flat-square&color=246959&labelColor=122333)](https://github.com/JhonatanDiass?tab=repositories)

</div>
