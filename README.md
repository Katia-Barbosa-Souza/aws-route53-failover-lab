# AWS Route 53 — Roteamento de Failover

Este laboratório demonstra a implementação de um mecanismo de failover automático utilizando o Amazon Route 53. A ideia é simples: se o servidor principal cair, o tráfego vai automaticamente pro servidor reserva, sem precisar de nenhuma intervenção manual.
 
---
## Arquitetura

- 2 instâncias EC2 (alta disponibilidade)
- 2 Availability Zones
- Route 53 com política de failover
- Health Check monitorando o servidor primário
- DNS como ponto de entrada da aplicação
---
 
## O que foi feito
 
O ambiente já vinha com duas instâncias EC2 rodando uma aplicação web (uma cafeteria com LAMP stack), cada uma em uma zona de disponibilidade diferente. Meu trabalho foi configurar o Route 53 para monitorar a instância principal e, caso ela falhasse, redirecionar tudo para a instância secundária.
 
### Confirmando o ambiente
 
Primeiro confirmei que as duas instâncias estavam rodando normalmente e que a aplicação funcionava nas duas. Cada site mostrava em qual zona estava rodando, o que ficou útil mais pra frente na hora de confirmar o failover.
 
![EC2 Instances](./images/ec2-instances.png)
 
![Site Primário](./images/primary-site.png)
 
![Site Secundário](./images/secondary-site.png)
 
### Criando o Health Check
 
Criei uma verificação de integridade no Route 53 apontando pro IP da instância principal, com intervalo de 10 segundos e threshold de 2 falhas consecutivas pra considerar o servidor como indisponível. Essa configuração reduz o tempo de detecção de falhas, permitindo que o failover ocorra de forma mais rápida e eficiente.
 
> Obs: a parte de notificação por e-mail via SNS não foi possível configurar nesse ambiente de lab.
 
![Health Check](./images/healthcheck-healthy.png)
 
### Configurando os registros DNS
 
Criei dois registros do tipo A na hosted zone com política de failover. O primeiro aponta pro IP da instância primária e tem o health check associado. O segundo aponta pra instância secundária e entra em ação automaticamente quando o primário falha.
 
![Hosted Zone Primary](./images/hosted-zone-records.png)
 
### Testando a resolução de DNS
 
Acessei o domínio configurado e confirmei que estava caindo na instância primária, na zona us-west-2a.
 
![DNS Test](./images/dns-test-primary.png)
 
### Simulando a falha
 
Parei manualmente a CafeInstance1 para simular uma queda real.
 
![Instance Stopped](./images/instance-stopped.png)
 
Logo depois o health check detectou que o endpoint parou de responder e mudou o status para não íntegro.
 
![Health Check Unhealthy](./images/healthcheck-unhealthy.png)
 
### Failover funcionando
 
Atualizei a página e o site continuou funcionando, agora servido pela instância secundária na zona us-west-2b. O domínio era o mesmo, mas o servidor por trás tinha mudado automaticamente.
 
![Failover](./images/failover.png)
 
---
 
## Resultado
 
O sistema funcionou como esperado. A troca aconteceu sem nenhuma ação manual, só com base na verificação de saúde que o Route 53 faz periodicamente. É exatamente esse tipo de configuração que garante que uma aplicação continue no ar mesmo quando algo falha em produção.
 
---
 
## Serviços utilizados
 
- Amazon Route 53
- Amazon EC2
- AWS CloudFormation (provisionou o ambiente base)

---

## 💡 Cenário real

Esse tipo de configuração é amplamente utilizado por aplicações críticas, onde a indisponibilidade pode causar impactos financeiros e operacionais, garantindo continuidade do serviço mesmo em caso de falhas de infraestrutura.

---

## 👩‍💻 Autora

**Katia Barbosa de Souza**  
*Estudante de Cloud Computing & Análise de Dados*

Explorando a AWS e o potencial dos dados para construir soluções práticas, eficientes e orientadas a resultados.

| [LinkedIn](https://www.linkedin.com/in/katiabarbosasouza/) | [Email](mailto:katiabarbosads@gmail.com) |

💡 *"A tecnologia transforma dados em decisões e oportunidades em resultados."* ☁️