### Infraestrutura, automação e segurança defensiva

Trabalho com redes, servidores e automação de operações. Gosto de levar ferramentas de segurança do "instalado" ao "operado": regras testadas, resposta automática, monitoramento da própria solução e documentação do que deu errado no caminho.

**Projeto em destaque:** [soc-fortigate-wazuh-soar](https://github.com/wtrafael/soc-fortigate-wazuh-soar), um laboratório de SOC com FortiGate WAF e Wazuh SIEM/SOAR:

- quarentena automática do IP atacante pela API do FortiGate, com bloqueio progressivo;
- inteligência de ameaças com listas públicas e MISP, nos dois sentidos;
- métricas e alarmes com Zabbix, heartbeat externo e backup cifrado com restauração testada;
- cuidado com LGPD: dados pessoais e segredos mascarados nos alertas.

**Ferramentas:** FortiGate · Wazuh · MISP · Zabbix · Linux · Docker · Python · Bash · PowerShell · GitHub Actions
