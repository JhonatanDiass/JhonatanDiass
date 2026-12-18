<div align="center">

# Jhonatan do Nascimento Dias

**Infraestrutura de TI · Redes · Segurança da Informação**

![PowerShell](https://img.shields.io/badge/PowerShell-172438?style=flat-square) ![Active Directory](https://img.shields.io/badge/Active_Directory-164563?style=flat-square) ![pfSense](https://img.shields.io/badge/pfSense-11566B?style=flat-square) ![Zabbix](https://img.shields.io/badge/Zabbix-10645E?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-087568?style=flat-square)

</div>

Atuo com infraestrutura e segurança de TI e curso Sistemas de Informação na UNESC. No dia a dia, acompanho a conectividade de lojas, investigo falhas de rede e automatizo tarefas de administração do Windows com PowerShell.

## Como trabalho

| Área | Na prática |
| --- | --- |
| Identidade e acesso | Organizo usuários e computadores no Active Directory e reviso o escopo de políticas de grupo (GPOs). |
| Redes | Investigo falhas de DNS, rotas de VPN e regras de acesso no pfSense. |
| Monitoramento | Uso Zabbix e Grafana para identificar as unidades afetadas por uma queda e acompanhar a recuperação dos links. |

## GeoNOC · Proposta de TCC

Quando várias lojas perdem conexão ao mesmo tempo, quais delas podem ter uma causa em comum?

Minha proposta é reunir alertas do Zabbix, um mapa no Grafana e chamados do GLPI. Quero testar se agrupar ocorrências por região e operadora ajuda a identificar falhas compartilhadas e priorizar o atendimento.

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

## Estudos em segurança defensiva

Estou aprofundando meus estudos em análise de logs, triagem de alertas e resposta a incidentes. Meu próximo objetivo é montar um laboratório com Wazuh para investigar eventos de autenticação do Windows.

[![Seguidores no GitHub](https://img.shields.io/github/followers/JhonatanDiass?label=Seguidores&style=flat-square&color=087568&labelColor=172438)](https://github.com/JhonatanDiass?tab=followers) [![Estrelas no GitHub](https://img.shields.io/github/stars/JhonatanDiass?label=Estrelas&style=flat-square&color=164563&labelColor=172438)](https://github.com/JhonatanDiass?tab=repositories)
