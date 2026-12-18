<div align="center">

<img src="assets/network-security-banner.svg" alt="Jhonatan Dias — Infraestrutura de redes e cibersegurança" width="100%" />

<br/>

[![Redes](https://img.shields.io/badge/NETWORKING-1D3547?style=for-the-badge)](#redes)
[![Segurança](https://img.shields.io/badge/CYBERSECURITY-16413D?style=for-the-badge)](#seguranca)
[![Automação](https://img.shields.io/badge/AUTOMATION-233C54?style=for-the-badge)](#automacao)
[![Observabilidade](https://img.shields.io/badge/OBSERVABILITY-174A49?style=for-the-badge)](#observabilidade)

</div>

## `❯ whoami`

Sou **Jhonatan do Nascimento Dias**, analista de sistemas com atuação em infraestrutura e segurança de TI e estudante de Sistemas de Informação na UNESC.

Meu foco é manter ambientes conectados, investigar incidentes, organizar acessos e automatizar tarefas operacionais. Tenho interesse especial na integração entre **NOC, SOC e automação de infraestrutura**.

## `❯ ls ~/skills`

<a id="redes"></a>
### 🌐 Redes e infraestrutura

![pfSense](https://img.shields.io/badge/pfSense-184654?style=flat-square&logo=pfsense&logoColor=white)
![UniFi](https://img.shields.io/badge/UniFi-184654?style=flat-square&logo=ubiquiti&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-23364B?style=flat-square)
![VLAN](https://img.shields.io/badge/VLAN-23364B?style=flat-square)
![VPN](https://img.shields.io/badge/VPN-23364B?style=flat-square)
![DNS](https://img.shields.io/badge/DNS-23364B?style=flat-square)

Diagnóstico de conectividade, roteamento, segmentação de rede, regras de firewall e acesso remoto.

<a id="seguranca"></a>
### 🛡️ Segurança e identidade

![Active Directory](https://img.shields.io/badge/Active_Directory-1D4942?style=flat-square)
![GPO](https://img.shields.io/badge/Group_Policy-1D4942?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows_Server-23364B?style=flat-square)
![Access Control](https://img.shields.io/badge/Access_Control-23364B?style=flat-square)

Administração de identidades, revisão de políticas de grupo, organização de permissões e controle de acesso.

<a id="automacao"></a>
### ⚙️ Automação e sistemas

![PowerShell](https://img.shields.io/badge/PowerShell-184654?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-184654?style=flat-square&logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-23364B?style=flat-square&logo=docker&logoColor=white)

Automação de tarefas administrativas e inventário, organização de ambientes Windows e apoio à operação de serviços.

<a id="observabilidade"></a>
### 📡 Monitoramento e operações

![Zabbix](https://img.shields.io/badge/Zabbix-184654?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-184654?style=flat-square&logo=grafana&logoColor=white)
![GLPI](https://img.shields.io/badge/GLPI-23364B?style=flat-square)

Análise de alertas, identificação de falhas de links, acompanhamento da disponibilidade e triagem de incidentes.

## `❯ cat ~/projects/geonoc`

<img src="assets/geonoc-architecture.svg" width="100%" alt="Arquitetura conceitual do GeoNOC: coleta no Zabbix, correlação por região e operadora, visualização no Grafana e triagem no GLPI." />

**GeoNOC** é minha proposta de TCC em observabilidade geográfica. Quero investigar como combinar alertas, região, operadora e histórico de ocorrências pode ajudar a identificar falhas compartilhadas e priorizar o atendimento de múltiplas unidades.

<details>
<summary><b>Ver um exemplo de triagem em PowerShell com dados fictícios</b></summary>

Neste cenário, cada linha representa o estado atual de um link. O script destaca grupos com pelo menos duas unidades distintas sem conexão.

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

**Resultado esperado** — lojas 01 e 02, região Norte, operadora A. O próximo passo seria comparar os horários de queda e verificar o estado dos links de contingência antes de atribuir a falha à operadora.

</details>

## `❯ tail -f ~/learning.log`

| Trilha de estudos | Objetivo |
| --- | --- |
| **SOC & SIEM** | Montar laboratório com Wazuh e investigar eventos de autenticação do Windows. |
| **Threat Detection** | Praticar análise de logs, triagem de alertas e resposta a incidentes. |
| **NetOps** | Aprofundar automação, configuração reproduzível e observabilidade de redes. |

## `❯ git status`

<div align="center">

[![Repositórios públicos](https://img.shields.io/badge/Ver_repositórios-1D3547?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JhonatanDiass?tab=repositories)
[![Seguidores](https://img.shields.io/github/followers/JhonatanDiass?label=Seguidores&style=for-the-badge&color=216557&labelColor=101C2B)](https://github.com/JhonatanDiass?tab=followers)
[![Estrelas](https://img.shields.io/github/stars/JhonatanDiass?label=Estrelas&style=for-the-badge&color=245A76&labelColor=101C2B)](https://github.com/JhonatanDiass?tab=repositories)

**Networks · Security · Automation**

</div>
