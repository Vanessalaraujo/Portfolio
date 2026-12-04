# Estudo de caso: restauração de acesso remoto (RDP) após troca de modem

Dezembro de 2026 · Vanessa Araujo

## Resumo

Uma clínica médica perdeu o acesso remoto por RDP ao seu servidor Windows depois que a operadora trocou o modem. Sem acesso administrativo ao servidor, identifiquei o equipamento na rede local por varredura, recriei o encaminhamento da porta no modem novo e confirmei que o endereço DDNS apontava para o novo IP público. O acesso remoto voltou a funcionar no mesmo dia, sem nenhuma mudança no servidor nem nos clientes de acesso.

## Contexto e problema

Os usuários da clínica acessam de fora um servidor Windows, cada um com o próprio login, por meio de um cliente RDP (Remmina). A conexão usa um endereço de DNS dinâmico (No-IP), que aponta para o IP público da conexão de internet da clínica.

- **Gatilho:** a operadora trocou o modem, e o equipamento novo veio com a configuração de fábrica.
- **Sintoma:** o acesso remoto ao servidor parou de funcionar.
- **Causa:** a regra de encaminhamento da porta 3389 (RDP), que existia no modem antigo, não estava no modem novo.
- **Restrição:** eu não tinha acesso administrativo ao servidor nem documentação da rede. O único acesso disponível era a uma estação da clínica, por AnyDesk, e ao painel do modem.

## Diagnóstico

O servidor foi localizado em seis passos, todos executados no prompt de comando da estação, sem acesso a ele.

| Passo | Comando | Objetivo | Resultado |
| --- | --- | --- | --- |
| 1 | `ipconfig` | Identificar a rede local e o gateway | Rede 192.168.0.0/24, gateway no .1 |
| 2 | `net view` | Listar os computadores pelo nome | Erro 1231: descoberta de rede desativada. Caminho descartado |
| 3 | `for /L %i in (1,1,254) do @ping -n 1 -w 100 192.168.0.%i \| find "TTL"` | Varrer a faixa e listar os hosts ativos | 20 hosts responderam |
| 4 | Leitura do TTL | Separar sistemas Windows (TTL 128) de outros equipamentos (TTL 64 e 255) | 12 hosts Windows. Dois candidatos com IP fixo baixo, fora da faixa distribuída por DHCP |
| 5 | `ping -a <IP>` | Resolver o nome do candidato | Nome não resolvido na rede |
| 6 | `mstsc /v:<IP>` | Confirmar qual host responde ao RDP | O primeiro candidato abriu a tela de credenciais: servidor identificado |

O raciocínio que reduziu a busca: servidores costumam ter IP fixo baixo, enquanto as estações recebem endereços automáticos numa faixa mais alta. Isso combinado com o TTL reduziu 20 hosts a dois candidatos, e o teste de RDP decidiu entre eles.

## Solução aplicada

Recriei no modem novo a mesma regra que existia no antigo. Não foi preciso mudar nada no servidor, no DNS dinâmico nem nos clientes.

| Campo do modem | Valor |
| --- | --- |
| Protocolo | TCP |
| IP de origem (WAN) | Qualquer (0.0.0.0) |
| Host LAN | IP interno do servidor |
| Porta WAN | 3389 |
| Porta do host LAN | 3389 |

Antes de considerar o problema resolvido, fiz duas verificações:

1. **CGNAT:** o IP WAN informado pelo modem era público, então o encaminhamento de porta poderia funcionar.
2. **DNS dinâmico:** `nslookup <hostname>` devolveu o mesmo IP WAN do modem. O registro já estava correto e não precisou ser atualizado.

## Validação

Um usuário conectou de fora da rede da clínica pelo Remmina, usando o mesmo endereço DNS dinâmico e as mesmas credenciais de antes, e o acesso funcionou.

O teste foi feito de propósito numa rede externa. Muitos modems não fazem o "retorno" de uma conexão que sai da rede interna para o próprio IP público (NAT loopback), e um teste feito de dentro da clínica poderia falhar mesmo com a regra correta.

## Riscos identificados e recomendações

A correção devolveu a rede ao estado anterior, e esse estado tem um risco alto: a porta padrão do RDP fica aberta para qualquer IP da internet, num servidor que guarda dados de saúde. RDP exposto é um dos vetores de entrada mais explorados em ataques de ransomware.

**Por que isso pesa juridicamente:** dados de saúde são dados pessoais sensíveis (LGPD, art. 5º, II, e art. 11). O controlador deve adotar medidas de segurança aptas a protegê-los (art. 46). Um incidente que afete esses dados tende a gerar o dever de comunicar a ANPD e os titulares (art. 48 e Resolução CD/ANPD nº 15/2024).

| Prioridade | Recomendação | Efeito |
| --- | --- | --- |
| Alta | Substituir a porta aberta por VPN (ex.: Tailscale ou WireGuard) | O RDP deixa de ficar exposto à internet |
| Alta | Restringir os IPs de origem na regra do modem, enquanto a VPN não existir | Só locais conhecidos alcançam o servidor |
| Alta | Exigir NLA, senhas fortes e bloqueio de conta após tentativas erradas | Dificulta ataques de força bruta |
| Média | Ativar o registro e o monitoramento de logons remotos | Permite detectar e investigar tentativas de acesso |
| Média | Documentar a rede (IPs fixos, regras do modem, conta do DNS dinâmico) e passar a tratar trocas de equipamento como mudança controlada, com registro da autorização | A próxima troca não depende de diagnóstico e deixa trilha para auditoria |

## Competências demonstradas

| Competência | Onde aparece no caso | Base de estudo |
| --- | --- | --- |
| NAT estático / encaminhamento de portas | Recriação da regra no modem | CCNA 3 (ENSA), módulo de NAT |
| Endereçamento IPv4 e redes privadas | Leitura da rede 192.168.0.0/24 e do IP WAN | CCNA 1 (ITN) |
| Reconhecimento de rede | Varredura por ping e identificação de sistemas pelo TTL | Segurança ofensiva (enumeração) |
| Verificação de CGNAT e DNS dinâmico | Comparação entre o IP WAN e o `nslookup` | Prática |
| Troubleshooting com restrição de acesso | Diagnóstico feito sem acesso ao servidor | Prática |
| Leitura de risco técnico e jurídico | Exposição do RDP relacionada à LGPD | GRC e LGPD |

O diferencial do caso é a última linha. A mesma pessoa resolveu o problema técnico e enxergou o risco que a solução deixa para o controlador dos dados.

## Notas de anonimização

Este registro omite tudo o que permitiria localizar ou atacar a rede da clínica:

- nome da clínica e do cliente;
- endereço do DNS dinâmico (hostname);
- IP público da conexão;
- IP interno exato do servidor e nomes de usuários;
- modelo do modem e operadora.

A faixa 192.168.0.0/24 foi mantida porque é a faixa padrão de fábrica de muitos modems e não identifica a rede. Como a porta do RDP continua exposta, publicar qualquer um dos itens acima entregaria o alvo a um atacante.
