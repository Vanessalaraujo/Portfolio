# Lab 01: montagem de um laboratório virtualizado para estudo de cybersecurity

Outubro de 2026 · Vanessa Araujo · Mentoria em Cybersecurity

## Objetivo

Montar, num único computador, um laboratório com três sistemas operacionais para estudo de segurança: Kali Linux (distribuição voltada a testes de invasão), Debian (Linux de servidor) e Windows.

## Ambiente

| Item | Detalhe |
| --- | --- |
| Máquina física (host) | Ubuntu Linux (kernel 7.0.0-44-generic), 16 GB de RAM, Intel Core i5-12400F (12ª geração) |
| Hypervisor | VMware Workstation Pro 25H2 (versão 25.0.0.24995812) |
| Organização | VMs agrupadas em pastas por projeto na biblioteca do VMware |

| VM | Papel | Origem | Memória | CPU | Disco | Rede |
| --- | --- | --- | --- | --- | --- | --- |
| Kali Mentoria | Máquina de ataque e ferramentas de segurança | Imagem pronta do projeto Kali | 4 GB | 4 | 80,1 GB | Bridged + Host-only |
| Debian Mentoria | Servidor Linux para comandos e serviços | Instalação a partir da ISO | 2 GB | 2 | 50 GB | Bridged |
| Windows mentoria | Estação Windows | Instalação a partir da ISO | 2 GB | 2 | 60 GB | NAT |

![Biblioteca do VMware com a pasta Mentoria](img/01-biblioteca.png)

## Passo a passo

### 1. Escolha do hypervisor

O roteiro da mentoria previa o VirtualBox. Instalei o VirtualBox e importei a imagem do Kali, mas nenhuma VM iniciava (detalhes em "Problemas e solução"). Como a correção exigia recompilar módulos do kernel do computador, segui a orientação do professor e montei o laboratório no VMware Workstation, que cumpre o mesmo papel: um hypervisor tipo 2, que roda sobre o sistema do computador e hospeda várias máquinas virtuais isoladas.

![Erro Kernel driver not installed no VirtualBox](img/02-erro-virtualbox.png)

### 2. Kali Linux

Usei a imagem de máquina virtual pronta, distribuída pelo próprio projeto Kali, o que dispensa a instalação manual. Configurei duas placas de rede:

- **Bridged:** a VM entra na rede local como mais um dispositivo, com acesso à internet para atualizar as ferramentas.
- **Host-only:** uma rede isolada, só entre o computador físico e as VMs, para falar com alvos de laboratório sem expô-los.

![ip a no Kali, com as duas interfaces](img/03-kali-ip.png)

A saída confirma as duas placas: `eth0` com `<IP-do-Kali>`, na rede local (bridged), e `eth1` com `<IP-host-only-do-Kali>`, na rede isolada criada pelo VMware (host-only). Os endereços MAC começam com `00:0c:29`, prefixo reservado ao VMware.

### 3. Debian

Criei a VM e instalei o sistema a partir da ISO oficial do Debian. A rede ficou em bridge, para que a máquina recebesse um IP da rede local e pudesse ser acessada por outros dispositivos nos exercícios seguintes.

### 4. Windows

Criei a VM e instalei o Windows 10 Enterprise Evaluation, versão 22H2 (build 19045.2006), a partir da ISO. A edição Evaluation é a versão gratuita de avaliação da Microsoft, com licença temporária, adequada para laboratório. A rede ficou em NAT: a VM acessa a internet "escondida" atrás do IP do computador físico e não fica visível para os outros dispositivos da rede.

### 5. Teste de comunicação

Com as três VMs ligadas, conferi o IP de cada uma (`ip a` no Kali e no Debian, `ipconfig` no Windows) e testei a comunicação entre elas com `ping`.

```
ping -c 4 <IP da máquina de destino>
```

![Ping do Kali para o Debian](img/04-ping.png)

Do Kali (`<IP-do-Kali>`) para o Debian (`<IP-do-Debian>`), pela rede bridged: 17 pacotes enviados, 17 recebidos, 0% de perda e tempo médio de 1,03 ms. O TTL 64 nas respostas é o valor inicial típico de sistemas Linux, coerente com o Debian do outro lado.

## Problemas e solução

| Problema | Causa | Solução |
| --- | --- | --- |
| VirtualBox não iniciava nenhuma VM: erro `Kernel driver not installed (rc=-1908)`, `VERR_VM_DRIVER_NOT_INSTALLED` | Os módulos de kernel do VirtualBox (`vboxdrv`, `vboxnetflt`, `vboxnetadp`, `vboxpci`) não estavam carregados no Ubuntu: `lsmod \| grep vbox` não retornou nada. A mensagem aponta duas causas possíveis. O Secure Boot foi descartado (`mokutil --sb-state` → `SecureBoot disabled`). Fica a outra: módulos não compilados para o kernel em uso, o que costuma acontecer quando faltam os headers do kernel ou quando o kernel é atualizado depois da instalação do VirtualBox (causa provável, não testada) | Corrigir exigiria instalar os headers do kernel e recompilar os módulos com `/sbin/vboxconfig` como root. Por orientação do professor, o laboratório foi migrado para o VMware Workstation |
| Aviso "Configurações inválidas detectadas" no adaptador de rede host-only do Kali, com o nome "Não selecionado" | A rede host-only do VirtualBox depende do módulo `vboxnetadp`, que não carregou. A interface host-only nunca foi criada | Resolvido junto com a migração: no VMware, o Kali ficou com uma placa bridged e uma host-only funcionando |

## Aprendizados

- O modo de rede decide quem enxerga quem. Os três modos usados aqui têm finalidades diferentes:

| Modo | Como a VM aparece | Quando usar |
| --- | --- | --- |
| Bridged | Como mais um dispositivo da rede local, com IP próprio | Quando outros dispositivos precisam alcançar a VM |
| NAT | Escondida atrás do IP do computador físico | Quando a VM só precisa de internet |
| Host-only | Numa rede isolada, só com o computador físico e outras VMs | Alvos vulneráveis e testes que não podem vazar |

- O NAT do hypervisor é o mesmo mecanismo do PAT estudado na CCNA: várias máquinas saem pela internet compartilhando um único endereço.
- Imagens prontas (o Kali) poupam tempo. A instalação pela ISO (Debian e Windows) ensina o que a imagem pronta esconde: particionamento, usuários e rede.

## Leitura de risco

Uma VM em bridge fica exposta aos outros dispositivos da rede local, e eles a ela. Para uma estação comum isso é aceitável, mas máquinas intencionalmente vulneráveis (como o Metasploitable, usado nos labs seguintes) devem ficar só em host-only. Ligadas em bridge, elas virariam uma porta de entrada para a rede de casa ou da empresa.

O Windows 10 também merece atenção: o suporte da Microsoft ao Windows 10 terminou em outubro de 2025, e o build instalado (19045.2006) é da ISO original, sem as atualizações acumuladas desde então. Por isso, a VM fica em NAT, sem exposição à rede local, e serve só para estudo.

Laboratório também tem dado sensível: credenciais anotadas na descrição das VMs não podem aparecer em prints publicados.

O mesmo raciocínio vale fora do laboratório: um teste de invasão só é legítimo contra sistemas próprios ou com autorização expressa do titular. Invadir dispositivo alheio sem autorização é crime (Código Penal, art. 154-A), e é por isso que todo pentest profissional começa com escopo e autorização por escrito.

## Fontes oficiais

- [Kali Linux: imagens de máquina virtual](https://www.kali.org/get-kali/#kali-virtual-machines)
- [Debian: download](https://www.debian.org/distrib/)
