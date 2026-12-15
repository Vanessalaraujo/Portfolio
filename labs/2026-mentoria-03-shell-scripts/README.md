# Lab 03: introdução a Shell Script no Linux

Dezembro de 2026 · Vanessa Araujo

## Objetivo

Criar, dar permissão e executar scripts Shell no Linux, do "olá mundo" até um script de administração que interage com o usuário, reinicia serviços e lista portas abertas. O foco é entender que um script é apenas uma sequência de comandos de terminal automatizada num arquivo.

## Ambiente

| Item | Configuração |
| --- | --- |
| Hypervisor | VMware Workstation |
| Máquina | Kali Linux |
| Shell / interpretador | bash (`#!/usr/bin/bash`) |
| Editor | nano |
| Pasta dos scripts | `~/scripts/shell` |

## Conceitos aplicados

| Conceito | O que é |
| --- | --- |
| `#!/usr/bin/bash` (shebang) | Primeira linha; define qual interpretador executa o script. |
| `# comentário` | Linha que não é executada; serve de documentação. |
| `chmod +x` | Dá ao arquivo permissão de execução (sem isso, o script não roda). |
| `./script.sh` | Executa o script a partir da pasta atual. |
| `variavel=valor` | Define uma variável (sem espaços no `=`). |
| `read variavel` | Lê um dado digitado pelo usuário e guarda na variável. |
| `$variavel` | Usa o valor da variável. |
| `$(comando)` | Substituição de comando: executa e insere a saída no texto. |

## Passo a passo

O fluxo de criação de qualquer script foi sempre o mesmo:

```
nano meu-script.sh      # escreve os comandos
chmod +x meu-script.sh  # dá permissão de execução
./meu-script.sh         # executa
```

A aula seguiu uma progressão de 10 scripts, cada um acrescentando um conceito.

### 1. Primeiro script — o básico
```
#!/usr/bin/bash
# meu primeiro script
echo "meu primeiro script executando"
```

### 2. Informação do sistema (comando em linha própria)
```
#!/usr/bin/bash
# informação do sistema
echo "sistema ligado por:"
uptime -p
```

### 3. Substituição de comando `$()`
O `$(uptime -p)` executa e cola o resultado na mesma linha do `echo`.
```
#!/usr/bin/bash
# informação do sistema
echo "sistema ligado por:" $(uptime -p)
```

### 4. Painel do sistema
```
#!/usr/bin/bash
# informação do sistema
echo "sistema ligado por:" $(uptime -p)
echo "diretorio atual:" $(pwd)
echo "usuario atual:" $(whoami)
```

### 5. Variáveis com valor fixo
```
#!/usr/bin/bash
# trabalhando com variaveis
ip=192.168.1.64
porta=444
echo "acessando o host: $ip na porta: $porta"
```

### 6 a 8. Entrada do usuário com `read`
Evolução de valor fixo para interativo: primeiro um `read`, depois um aviso antes dele, depois dois `read` (ip e porta).
```
#!/usr/bin/bash
# trabalhando com variaveis
echo "digite o ip:"
read ip
echo "digite porta:"
read porta
echo "acessando o host: $ip na porta: $porta"
```

### 9. Variável + ação real (ping)
```
#!/usr/bin/bash
echo "teste de ping"
echo "digite o ip:"
read ip
ping -c4 $ip
```

### 10. Gerenciamento de serviços
Combina entrada do usuário, reinício de serviço, listagem de processos e de portas — um script de administração de verdade.
```
#!/usr/bin/bash
# trabalhando com serviços
echo "digite o serviço a ser iniciado:"
read servico
sudo service $servico restart
echo "serviços ativos:"
ps aux | grep $servico
echo "portas abertas:"
netstat -nltp
```

## Problemas e solução

| Problema | Causa | Solução |
| --- | --- | --- |
| Script não executa | Faltava permissão de execução | `chmod +x script.sh` |
| `Permission denied` ao salvar no nano | Estava numa pasta sem permissão de escrita (ex.: `/etc`) | Trabalhar na própria pasta (`~`) |
| Variável não substituía | Espaço na atribuição (`var = valor`) | Escrever sem espaços: `var=valor` |
| Saída em duas linhas em vez de uma | Comando em linha separada | Usar substituição de comando `$(comando)` dentro do `echo` |

## Aprendizados

- Um script é um arquivo de texto com comandos; roda de cima para baixo após receber `chmod +x`.
- `$(comando)` executa e insere a saída no texto — a diferença entre uma saída "colada" e uma em linha separada.
- `read` transforma um script estático em interativo.
- Boas práticas: comentar com `#`, usar nomes de variáveis descritivos sem caracteres especiais, não pôr espaços na atribuição e testar cada script isoladamente.

## Leitura de risco

Scripts são poderosos e, por isso, carregam riscos que interessam à segurança:

- **Entrada do usuário sem validação (injeção).** Scripts que fazem `read` de um valor e o usam direto num comando (como `ping -c4 $ip` ou `service $servico restart`) confiam no que foi digitado. Num contexto real, um valor malicioso pode alterar o comportamento do comando. A defesa é validar a entrada antes de usá-la.
- **Uso de `sudo` dentro de scripts.** O script 10 roda `sudo service`. Um script com `sudo` que outra pessoa possa editar vira um caminho para escalada de privilégio: quem altera o script executa comandos como root. Por isso a permissão do arquivo importa (o `-rwxrwxr-x` dá escrita ao grupo, o que em produção seria permissivo demais).
- **Valores fixos no código (hardcoded).** Deixar IPs, portas ou credenciais fixos no script é frágil e, no caso de senha, um vazamento. O ideal é receber por `read` ou por variável de ambiente.
- **Relação com a LGPD.** Scripts costumam automatizar tratamento de dados. Um script que processa dados pessoais sem controle de acesso adequado é um risco de segurança da informação (art. 46 da LGPD). O mesmo rigor de permissão e validação vale aqui.

## Notas de anonimização

Lab 100% em ambiente virtualizado de treino (VMware). Todos os endereços são de faixas privadas de laboratório (RFC 1918) e não identificam nenhuma rede real.
