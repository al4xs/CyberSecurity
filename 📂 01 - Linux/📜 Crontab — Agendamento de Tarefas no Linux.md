## 1. O que é o Crontab?

O `crontab` é uma ferramenta do Linux utilizada para agendar a execução automática de comandos e scripts em horários ou intervalos determinados.

Seu nome vem de **cron table**, ou tabela de agendamento.

Com ele, podemos configurar o sistema para executar tarefas sem precisar iniciá-las manualmente.

Por exemplo:

- Executar um script Python todos os dias.
- Fazer backup de diretórios automaticamente.
- Atualizar informações periodicamente.
- Verificar a disponibilidade de serviços.
- Limpar arquivos temporários.
- Executar verificações de segurança.
- Registrar informações do sistema em logs.

O agendamento é gerenciado pelo serviço `cron`, que verifica as tarefas programadas e inicia sua execução nos horários correspondentes.

### 1.1. Diferença entre cron e crontab

Embora estejam relacionados, não são a mesma coisa:

| Componente | Função |
|---|---|
| `cron` | Serviço responsável por executar tarefas agendadas. |
| `crontab` | Ferramenta e tabela que permitem configurar os agendamentos. |
| `crond` | Nome utilizado para o daemon cron em algumas distribuições. |

O `cron` trabalha em segundo plano, enquanto o `crontab` é utilizado para configurar as tarefas.

### 1.2. Como funciona internamente?

O funcionamento básico pode ser representado assim:

```mermaid
flowchart TD
    A[Usuário configura o crontab] --> B[Crontab é armazenado]
    B --> C[Serviço cron monitora os agendamentos]
    C --> D{Horário corresponde?}
    D -->|Não| C
    D -->|Sim| E[Executa o comando]
    E --> F[Processo é iniciado]
    F --> G[Comando termina]
    G --> C
```

O serviço cron verifica os agendamentos e inicia os comandos quando os campos de data e horário correspondem ao momento atual.

O comando executado é iniciado como um processo separado. Portanto, o cron não precisa manter um terminal aberto para que a tarefa funcione.

---

## 2. Verificando o serviço Cron

Antes de configurar tarefas, é interessante verificar se o serviço está instalado e em execução.

### 2.1. Verificar o estado do serviço

```bash
systemctl status cron
```

Parâmetros e elementos:

| Elemento | Função |
|---|---|
| `systemctl` | Gerencia serviços do sistema. |
| `status` | Exibe o estado de um serviço. |
| `cron` | Nome do serviço em sistemas como Ubuntu e Debian. |

Possíveis estados:

- `active (running)`: serviço em execução.
- `inactive (dead)`: serviço parado.
- `failed`: ocorreu uma falha ao iniciar ou executar o serviço.

Em algumas distribuições, o serviço pode se chamar `crond`.

### 2.2. Iniciar o serviço

```bash
sudo systemctl start cron
```

### 2.3. Habilitar inicialização automática

```bash
sudo systemctl enable cron
```

Isso configura o serviço para iniciar automaticamente durante a inicialização do sistema.

### 2.4. Iniciar e habilitar ao mesmo tempo

```bash
sudo systemctl enable --now cron
```

O parâmetro `--now` também inicia o serviço imediatamente.

---

## 3. Entendendo a estrutura do Crontab

A sintaxe tradicional de uma entrada no crontab é:

```text
MINUTO HORA DIA_DO_MÊS MÊS DIA_DA_SEMANA COMANDO
```

Cada campo controla uma parte do agendamento.

| Campo | Valores permitidos | Significado |
|---|---|---|
| Minuto | 0–59 | Minuto da execução. |
| Hora | 0–23 | Hora da execução. |
| Dia do mês | 1–31 | Dia do mês. |
| Mês | 1–12 | Mês do ano. |
| Dia da semana | 0–7 | Dia da semana. |
| Comando | Texto | Comando ou script executado. |

No campo de dia da semana, geralmente:

| Valor | Dia |
|---|---|
| 0 ou 7 | Domingo |
| 1 | Segunda-feira |
| 2 | Terça-feira |
| 3 | Quarta-feira |
| 4 | Quinta-feira |
| 5 | Sexta-feira |
| 6 | Sábado |

### 3.1. O significado dos caracteres especiais

O cron utiliza caracteres especiais para representar diferentes tipos de agendamento.

| Símbolo | Significado | Exemplo |
|---|---|---|
| `*` | Qualquer valor | `* * * * *` |
| `,` | Lista de valores | `0,30 * * * *` |
| `-` | Intervalo de valores | `1-5 * * * *` |
| `/` | Intervalo entre valores | `*/10 * * * *` |

#### Asterisco (`*`)

Representa todos os valores possíveis daquele campo.

```cron
* * * * * comando
```

Executa o comando a cada minuto.

#### Vírgula (`,`)

Permite selecionar valores específicos.

```cron
0 8,12,18 * * * comando
```

Executa às 08h, 12h e 18h.

#### Hífen (`-`)

Define um intervalo.

```cron
0 8-18 * * * comando
```

Executa a cada hora cheia, das 08h às 18h.

#### Barra (`/`)

Define intervalos de repetição.

```cron
*/5 * * * * comando
```

Executa a cada cinco minutos.

---

## 4. Abrindo e editando o Crontab

Para editar os agendamentos do usuário atual:

```bash
crontab -e
```

Na primeira execução, o sistema pode solicitar a escolha de um editor de texto.

Para visualizar os agendamentos:

```bash
crontab -l
```

Para remover todos os agendamentos do usuário atual:

```bash
crontab -r
```

**Atenção:** o comando `crontab -r` remove todas as tarefas daquele usuário. Utilize com cuidado.

### 4.1. Principais opções

| Opção | Função |
|---|---|
| `-e` | Edita o crontab. |
| `-l` | Lista os agendamentos. |
| `-r` | Remove o crontab. |
| `-u usuário` | Especifica outro usuário. |

Exemplo:

```bash
sudo crontab -u root -l
```

Exibe os agendamentos pertencentes ao usuário root.

O `sudo` permite executar a operação com privilégios administrativos.

**Importante:** cada usuário possui seu próprio crontab. O crontab do usuário root é diferente daquele do usuário comum.

---

## 5. Exemplos práticos de agendamento

Agora vamos aplicar os conceitos.

### 5.1. Executar um comando a cada minuto

```cron
* * * * * date
```

Executa `date` a cada minuto.

O comando `date` exibe a data e o horário atual.

### 5.2. Executar a cada cinco minutos

```cron
*/5 * * * * date
```

Executa a cada cinco minutos.

### 5.3. Executar todos os dias às 08h

```cron
0 8 * * * /usr/bin/python3 /home/usuario/script.py
```

Executa um script Python todos os dias às 08h.

### 5.4. Executar toda segunda-feira às 09h

```cron
0 9 * * 1 /home/usuario/scripts/relatorio.sh
```

Executa o script toda segunda-feira às 09h.

### 5.5. Executar no primeiro dia de cada mês

```cron
0 0 1 * * /home/usuario/scripts/backup.sh
```

Executa o backup à meia-noite do primeiro dia de cada mês.

### 5.6. Executar de segunda a sexta-feira

```cron
0 7 * * 1-5 /home/usuario/scripts/verificacao.sh
```

Executa às 07h, de segunda a sexta-feira.

### 5.7. Executar duas vezes por hora

```cron
0,30 * * * * /home/usuario/scripts/monitoramento.sh
```

Executa nos minutos 00 e 30 de cada hora.

---

## 6. Redirecionamento de saída e logs

Uma tarefa agendada pode produzir mensagens de saída ou erros.

Se não houver tratamento adequado, essas informações podem ser encaminhadas pelo mecanismo de correio local do sistema, dependendo da configuração.

Podemos utilizar redirecionamento para registrar a execução em arquivos.

### 6.1. Salvar a saída em um arquivo

```cron
*/5 * * * * /home/usuario/scripts/monitoramento.sh > /home/usuario/logs/monitoramento.log
```

O operador `>` direciona a saída padrão para um arquivo, substituindo o conteúdo anterior.

### 6.2. Acrescentar informações ao log

```cron
*/5 * * * * /home/usuario/scripts/monitoramento.sh >> /home/usuario/logs/monitoramento.log
```

O operador `>>` acrescenta novas informações ao final do arquivo.

### 6.3. Registrar saída e erros

```cron
*/5 * * * * /home/usuario/scripts/monitoramento.sh >> /home/usuario/logs/monitoramento.log 2>&1
```

Entendendo os operadores:

| Elemento | Função |
|---|---|
| `>` | Redireciona a saída padrão. |
| `>>` | Acrescenta a saída ao arquivo. |
| `2>` | Redireciona a saída de erro. |
| `2>&1` | Direciona a saída de erro para o mesmo destino da saída padrão. |

Isso facilita a investigação de falhas.

---

## 7. Criando uma tarefa automatizada com Python

Vamos criar um pequeno programa que registra a data e o horário de cada execução.

### 7.1. Criar o diretório

```bash
mkdir -p ~/scripts ~/logs
```

O parâmetro `-p` cria os diretórios necessários e não apresenta erro caso já existam.

### 7.2. Criar o script Python

Arquivo:

`~/scripts/registro.py`

```python
from datetime import datetime
from pathlib import Path

log = Path.home() / "logs" / "registro.log"

agora = datetime.now().strftime("%d/%m/%Y %H:%M:%S")

with log.open("a", encoding="utf-8") as arquivo:
    arquivo.write(f"Execução realizada: {agora}\n")

print(f"Registro salvo: {agora}")
```

### 7.3. Entendendo o código

**`datetime`**

Biblioteca utilizada para trabalhar com datas e horários.

**`Path`**

Classe da biblioteca `pathlib` utilizada para representar e manipular caminhos do sistema de arquivos.

**`Path.home()`**

Retorna o diretório pessoal do usuário atual.

**`open("a")`**

Abre o arquivo no modo de acréscimo, preservando os registros anteriores.

**`strftime()`**

Formata a data e o horário de acordo com o padrão especificado.

### 7.4. Testar manualmente

```bash
python3 ~/scripts/registro.py
```

Verificar o conteúdo:

```bash
cat ~/logs/registro.log
```

### 7.5. Automatizar com Crontab

Abra:

```bash
crontab -e
```

Adicione:

```cron
*/5 * * * * /usr/bin/python3 /home/usuario/scripts/registro.py
```

Substitua `/home/usuario` pelo caminho real do seu diretório pessoal.

Agora o programa será executado automaticamente a cada cinco minutos.

---

## 8. Cuidados importantes ao utilizar Crontab

O ambiente de execução do cron pode ser diferente daquele encontrado em um terminal interativo.

Por isso, alguns cuidados são necessários.

### 8.1. Utilize caminhos absolutos

Evite depender de caminhos relativos.

Em vez de:

```cron
* * * * * pyth'on3 script.py
```

Prefira:

```cron
* * * * * /usr/bin/python3 /home/usuario/scripts/script.py
```

Isso reduz problemas relacionados ao diretório de trabalho e à variável `PATH`.

### 8.2. Permissões de execução

Se estiver executando um script shell diretamente:

```cron
*/10 * * * * /home/usuario/scripts/backup.sh
```

Verifique se ele possui permissão de execução:

```bash
chmod +x ~/scripts/backup.sh
```

Também é necessário que o usuário responsável pelo agendamento tenha permissão para acessar e executar o arquivo.

### 8.3. Variáveis de ambiente

O cron geralmente utiliza um ambiente mais limitado que o terminal.

Uma variável pode ser definida no próprio crontab:

```cron
PATH=/usr/local/bin:/usr/bin:/bin
```

Também é possível definir variáveis específicas:

```cron
SHELL=/bin/bash
```

### 8.4. Evite sobreposição de tarefas

Imagine que um script demora 15 minutos para terminar, mas está agendado para executar a cada 5 minutos.

Dependendo de sua implementação, novas instâncias poderão começar enquanto as anteriores ainda estão em execução.

Isso pode provocar:

- Processos duplicados.
- Consumo excessivo de recursos.
- Escritas simultâneas em arquivos.
- Conflitos de execução.

Uma solução para impedir execuções simultâneas é utilizar `flock`.

Exemplo:

```cron
*/5 * * * * /usr/bin/flock -n /tmp/monitoramento.lock /usr/bin/python3 /home/usuario/scripts/monitoramento.py
```

O `flock` utiliza um bloqueio de arquivo para controlar o acesso concorrente.

O parâmetro `-n` significa que a tentativa não ficará aguardando caso o bloqueio já esteja ocupado.

---

## 9. Crontab na perspectiva de segurança Linux

O cron também é importante para auditoria, monitoramento e análise de persistência em sistemas Linux.

### 9.1. Por que o Crontab é relevante para um pentest?

Agendamentos podem ser utilizados para executar tarefas legítimas de administração, mas também podem ser abusados por invasores para manter a execução periódica de programas.

Por isso, durante uma análise de segurança, é importante identificar:

- Quais usuários possuem tarefas agendadas.
- Quais scripts são executados automaticamente.
- Quais arquivos são chamados pelos agendamentos.
- Quais permissões esses arquivos possuem.
- Se existem comandos desconhecidos.
- Se algum agendamento executa arquivos em diretórios graváveis por usuários não confiáveis.

### 9.2. Listar agendamentos do usuário atual

```bash
crontab -l
```

### 9.3. Consultar os agendamentos do root

```bash
sudo crontab -l
```

### 9.4. Verificar os diretórios de tarefas do sistema

```bash
ls -la /etc/cron.d/
ls -la /etc/cron.hourly/
ls -la /etc/cron.daily/
ls -la /etc/cron.weekly/
ls -la /etc/cron.monthly/
```

Esses diretórios podem conter tarefas agendadas pelo sistema ou por pacotes instalados.

### 9.5. Consultar configurações gerais

```bash
cat /etc/crontab
```

Diferentemente do crontab individual, o arquivo `/etc/crontab` possui um campo adicional para identificar o usuário responsável pela execução.

Sua estrutura é:

```text
MINUTO HORA DIA MÊS DIA_DA_SEMANA USUÁRIO COMANDO
```

Exemplo:

```cron
0 3 * * * root /usr/local/bin/backup.sh
```

Nesse caso, a tarefa está configurada para ser executada pelo usuário `root`.

### 9.6. Consultar registros de execução

Em sistemas Ubuntu e Debian, podemos consultar registros do serviço:

```bash
sudo journalctl -u cron
```

Para acompanhar as novas mensagens:

```bash
sudo journalctl -u cron -f
```

O parâmetro `-f` acompanha os registros em tempo real.

Dependendo da configuração do sistema, também pode ser útil consultar:

```bash
sudo grep CRON /var/log/syslog
```

### 9.7. Identificar possíveis tarefas suspeitas

Durante uma auditoria, observe especialmente:

- Scripts localizados em `/tmp` ou diretórios temporários.
- Comandos que executam arquivos desconhecidos.
- Agendamentos executados como root sem justificativa.
- Scripts com permissões de escrita excessivas.
- Comandos que baixam e executam conteúdo externo.
- Alterações recentes em arquivos de agendamento.

**Importante:** um agendamento desconhecido não significa automaticamente que o sistema foi comprometido. É necessário investigar sua origem, finalidade e contexto.

---

## 10. Laboratório prático

Vamos realizar um pequeno laboratório para entender o funcionamento do cron.

### Objetivo

Criar uma tarefa que registre automaticamente a execução de um script a cada minuto.

### Etapa 1 — Criar o script

```bash
mkdir -p ~/laboratorio-cron
nano ~/laboratorio-cron/teste.sh
```

Conteúdo:

```bash
#!/bin/bash

echo "Cron executado em: $(date)" >> "$HOME/laboratorio-cron/execucoes.log"
```

### Etapa 2 — Adicionar permissão de execução

```bash
chmod +x ~/laboratorio-cron/teste.sh
```

### Etapa 3 — Testar manualmente

```bash
~/laboratorio-cron/teste.sh
```

### Etapa 4 — Configurar o agendamento

```bash
crontab -e
```

Adicione:

```cron
* * * * * /home/usuario/laboratorio-cron/teste.sh
```

Lembre-se de substituir `/home/usuario` pelo caminho correto.

### Etapa 5 — Verificar os resultados

Aguarde alguns minutos e execute:

```bash
cat ~/laboratorio-cron/execucoes.log
```

Você deverá encontrar registros com os horários em que o script foi executado.

### Etapa 6 — Remover o agendamento

Abra novamente:

```bash
crontab -e
```

Remova a linha criada no laboratório.

O arquivo de log pode ser mantido para consulta.

---

## 11. Exercícios

### Exercício 1 — Agendamento básico

Como configurar uma tarefa para executar todos os dias às 22h?

### Exercício 2 — Intervalos

Qual expressão executa um comando a cada 15 minutos?

### Exercício 3 — Dias da semana

Como configurar uma tarefa para executar às 08h de segunda a sexta-feira?

### Exercício 4 — Logs

Qual operador deve ser utilizado para acrescentar informações ao final de um arquivo sem apagar os registros anteriores?

### Exercício 5 — Auditoria

Quais comandos você utilizaria para investigar os agendamentos do usuário atual, do root e as tarefas do sistema?

### Exercício 6 — Prática

Crie um script que registre:

- Data e horário.
- Nome do usuário.
- Nome do computador.

Configure o cron para executar esse script a cada cinco minutos.

---

## 12. Referências técnicas

- `man crontab` — Manual da ferramenta crontab.
- `man 5 crontab` — Formato e sintaxe das tabelas de agendamento.
- `man cron` — Manual do serviço cron.
- `man systemctl` — Gerenciamento de serviços.
- [Cron — Debian Wiki](https://wiki.debian.org/cron)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
````