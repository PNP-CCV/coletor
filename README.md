# Manual do Coletor — Guia do Usuário

Guia do usuário final: instale o Docker, prepare a máquina e suba a stack completa com um único comando.

## Sumário

1. [O que é o Coletor](#1-o-que-é-o-coletor)
2. [Instalar o Docker](#2-instalar-o-docker)
   - [Linux](#linux-servidor)
   - [Windows](#windows)
   - [macOS](#macos)
   - [Verificar a instalação](#verificar-a-instalação)
3. [Instalar o Coletor](#3-instalar-o-coletor)
4. [Configuração inicial](#4-configuração-inicial)
5. [Usando o Coletor](#5-usando-o-coletor)
   - [Subir a stack](#subir-a-stack)
   - [Ver o estado](#ver-o-estado)
   - [Acompanhar logs](#acompanhar-logs)
   - [Atualizar](#atualizar)
   - [Voltar à versão anterior](#voltar-à-versão-anterior)
   - [Derrubar a stack](#derrubar-a-stack)
   - [Fazer backup e restaurar](#fazer-backup-e-restaurar)
6. [Solução de problemas](#6-solução-de-problemas)

## 1. O que é o Coletor

O **Coletor** é um programa único que sobe toda a aplicação para você. Basta rodar `coletor up` para ligar tudo e `coletor down` para desligar.

Para funcionar, o Coletor só precisa de uma coisa instalada na máquina: o **Docker**. O resto ele resolve sozinho.

> **Em três passos**
> Instalar o Docker → instalar o Coletor → rodar `coletor up`. As seções abaixo cobrem cada passo.

## 2. Instalar o Docker

O Coletor precisa do **Docker Engine** e do plugin **Docker Compose**. Escolha abaixo as instruções para o seu sistema operacional.

### Linux `servidor`

No Ubuntu, Debian e na maioria das distribuições, o jeito mais simples é o script oficial do Docker, que já inclui o plugin Compose:

```bash
# Baixa e executa o instalador oficial do Docker
$ curl -fsSL https://get.docker.com | sudo sh

# Recomendado: usar o Docker (e o Coletor) sem digitar "sudo" toda vez:
$ sudo usermod -aG docker $USER
# saia e entre na sessão de novo para valer
```

> **Por que entrar no grupo `docker`?**
> Assim você roda o `coletor` como o seu próprio usuário, sem `sudo`. Isso importa: o Coletor guarda os dados na sua pasta pessoal, e rodar com `sudo` os criaria no perfil errado (o do root). Veja a [seção 4](#4-configuração-inicial).

Depois, garanta que o serviço do Docker está ligado e inicia junto com a máquina:

```bash
$ sudo systemctl enable --now docker
```

### Windows

No Windows, instale o **Docker Desktop**, que já vem com o Engine e o Compose:

1. Baixe o instalador em [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/).
2. Execute o instalador e aceite ativar o **WSL 2** quando solicitado.
3. Reinicie o computador se for pedido.
4. Abra o **Docker Desktop** e espere o ícone indicar que está "rodando".

### macOS

No Mac, instale o **Docker Desktop** (existe versão para chips Apple Silicon — M1/M2/M3 — e para Intel):

1. Baixe em [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/), escolhendo a versão certa para o seu chip.
2. Abra o arquivo `.dmg` e arraste o Docker para a pasta *Aplicativos*.
3. Abra o Docker, conceda as permissões pedidas e espere ficar "rodando".

### Verificar a instalação

Abra um terminal (no Windows, o *PowerShell*) e rode:

```bash
$ docker --version
$ docker compose version
```

Se os dois comandos mostrarem um número de versão, o Docker está pronto. Para um teste final:

```bash
$ docker run hello-world
```

> **Deu certo?**
> Se apareceu a mensagem *"Hello from Docker!"*, está tudo funcionando. Pode seguir para instalar o Coletor.

## 3. Instalar o Coletor

O Coletor é um **único arquivo executável** — não há instalador. Baixe a versão mais recente na página de releases:

> 🔗 **Download:** <https://github.com/PNP-CCV/coletor/releases/latest>

Escolha o arquivo do seu sistema:

| Arquivo | Sistema |
| --- | --- |
| `coletor` | Linux x86-64 |
| `coletor.exe` | Windows x86-64 |
| `coletor-darwin-arm64` | macOS Apple Silicon (M1 ou mais novo) |
| `coletor-darwin-amd64` | macOS Intel |

### Linux

```bash
# Baixe o executável (Linux x86-64)
$ curl -L -o coletor https://github.com/PNP-CCV/coletor/releases/latest/download/coletor

# Dê permissão de execução e mova para um diretório do sistema
$ chmod +x coletor
$ sudo mv coletor /usr/local/bin/

# Confirme que o sistema encontra o programa
$ coletor --help
```

### macOS

Troque `arm64` por `amd64` se o seu Mac for Intel (menu  → *Sobre este Mac*).

```bash
$ curl -L -o coletor https://github.com/PNP-CCV/coletor/releases/latest/download/coletor-darwin-arm64
$ chmod +x coletor
$ sudo mv coletor /usr/local/bin/
$ coletor --help
```

> **Se o macOS disser que "não foi possível verificar o desenvolvedor"**
> O executável não é assinado. Libere-o uma vez com `xattr -d com.apple.quarantine /usr/local/bin/coletor` e rode de novo. Baixando pelo `curl` acima isso normalmente não acontece — o aviso aparece quando o download é feito pelo navegador.

### Windows

Baixe o `coletor.exe`, coloque numa pasta de sua preferência (por exemplo `C:\coletor\`) e, no PowerShell, execute a partir dessa pasta:

```powershell
PS> cd C:\coletor
PS> .\coletor.exe --help
```

> **Dica**
> Se `coletor --help` listar os comandos `up`, `down`, `status`, `logs` e `update`, a instalação está correta.

## 4. Configuração inicial

**Não há nada para configurar.** O Coletor já vem com todas as definições embutidas: portas, banco de dados e endereços dos serviços. Você não precisa criar nem editar arquivos.

Só existem dois pontos de atenção no primeiro uso:

> ⚠️ **1. Não rode o Coletor com `sudo`**
> A pasta de dados fica no diretório do **seu usuário**, então o Coletor **não precisa de administrador**. Rodar com `sudo` criaria os dados no perfil errado (o do root) e poderia confundir as próximas execuções. No Linux, basta seu usuário estar no grupo `docker` (veja a [seção 2](#linux-servidor)); no Windows/macOS, o Docker Desktop já cuida disso.

> ⚠️ **2. O primeiro `coletor up` baixa as imagens**
> Na primeira vez, o Coletor baixa os componentes da aplicação pela internet. Pode levar alguns minutos, dependendo da conexão. Nas próximas vezes é quase instantâneo.

Os dados ficam guardados numa pasta do **seu usuário**, gerenciada pelo próprio Coletor:

| Sistema | Pasta de dados |
| --- | --- |
| Linux | `~/.local/share/coletor` |
| macOS | `~/Library/Application Support/coletor` |
| Windows | `%LocalAppData%\coletor` |

## 5. Usando o Coletor

São sete comandos. No Linux, rode-os **sem `sudo`** — para isso, seu usuário precisa estar no grupo `docker` (veja a [seção 2](#linux-servidor)). No Windows/macOS, com o Docker Desktop aberto, rode normalmente.

### Subir a stack

Liga todos os serviços. É o comando principal do dia a dia.

```bash
$ coletor up
```

Quando terminar, a aplicação está no ar. Você pode fechar o terminal — os serviços continuam rodando em segundo plano.

Por padrão a aplicação web fica disponível na porta **8000**. Para publicar noutra porta do computador (por exemplo, se a 8000 já estiver em uso), use `--port`:

```bash
$ coletor up --port 9090
```

> A porta escolhida **fica salva**: os próximos `coletor up` e `coletor update` continuam usando a 9090, sem precisar repetir `--port`. Para voltar ao padrão, rode `coletor up --port 8000`.

### Ver o estado

Mostra quais serviços estão ligados e se estão saudáveis.

```bash
$ coletor status
```

### Acompanhar logs

Mostra as mensagens dos serviços em tempo real — útil para verificar se algo deu errado. Pressione `Ctrl + C` para parar de acompanhar (isso *não* desliga a aplicação).

```bash
# Logs de todos os serviços
$ coletor logs

# Logs de um serviço específico (ex.: o servidor web)
$ coletor logs web
```

### Atualizar

Atualiza o próprio Coletor, faz um backup, baixa a versão mais nova dos componentes e reinicia a aplicação com ela.

```bash
$ coletor update
```

Primeiro, o Coletor verifica se há uma versão mais nova **do próprio programa**. Se houver, ele baixa o arquivo, confere se veio certo, troca o executável e continua a atualização sozinho. Se a troca falhar, o programa antigo continua funcionando, a aplicação **não** é atualizada e a mensagem mostra como trocar o executável à mão.

> ⚠️ **Sua versão é a 0.0.14 ou anterior?** Ela ainda não troca o próprio executável. Faça isso à mão uma última vez: baixe a versão nova como na [seção 3](#3-instalar-o-coletor), coloque-a no lugar da antiga e rode `coletor update`. Seus dados não são afetados. Para ver sua versão: `coletor --version`.

> 🔑 Se o `coletor` está numa pasta do sistema, como `/usr/local/bin`, ele usa o `sudo` só para trocar o executável e pode pedir a sua senha. Continue rodando `coletor update` **sem** `sudo` na frente.

> ℹ️ Os comandos `up`, `status`, `logs` e `down` só avisam que há uma versão nova. Sem internet, a verificação é ignorada. No Windows, depois da troca, o programa antigo fica na mesma pasta com o nome `coletor.exe.old`, e você pode apagá-lo.

O backup é automático e fica na pasta `backups`, dentro da pasta de dados (veja a tabela da [seção 4](#4-configuração-inicial)). Se ele falhar, por falta de espaço em disco, por exemplo, o Coletor **não atualiza** e a aplicação continua na versão em que estava. Ficam guardados os 3 últimos backups e todos os dos últimos 7 dias; os mais antigos são apagados na atualização seguinte.

> 💡 Atualize com a aplicação ligada e sem extração ou envio em andamento. Assim o backup sai completo, traz no nome a versão que estava em uso, e nada é interrompido no meio.

> ⚠️ Esses backups contêm as senhas dos provedores de dados e ficam **neste computador**. Eles servem para desfazer uma atualização, não para proteger contra a perda do disco. Para isso, continue fazendo o [`coletor backup`](#fazer-backup-e-restaurar) e guardando o arquivo em outro lugar.

### Voltar à versão anterior

Se a versão nova der problema, ou se a aplicação não subir depois de atualizar, dá para voltar. O `coletor update` mostra na tela os dois comandos já preenchidos, com a versão e o arquivo certos. Rode-os **nesta ordem**:

```bash
$ coletor update --app-version 1.21.0
$ coletor restore "/home/usuario/.local/share/coletor/backups/coletor-backup-20261222-185059-1.21.0.tar.gz"
```

O primeiro sobe a versão antiga. O segundo devolve os dados de antes da atualização, porque a versão nova pode ter alterado o banco. **O que foi feito depois da atualização se perde.** Se o primeiro comando terminar em erro, rode o segundo mesmo assim.

Se você não tem mais a mensagem, procure o arquivo na pasta `backups`: o nome traz a data, a hora e, se a aplicação estava ligada, a versão em uso.

> ℹ️ O Coletor continua na versão escolhida até o próximo `coletor update`, que volta a baixar a mais nova.

> ⚠️ A opção `coletor update --no-backup` pula o backup. Sem ele, **não há como desfazer** essa atualização. Use só se o backup falhar e você já tiver uma cópia recente dos dados.

### Derrubar a stack

Desliga a aplicação. **Por padrão, os dados são preservados** — ao rodar `up` de novo, tudo volta como estava.

```bash
$ coletor down
```

Se você quiser deixar o servidor **totalmente limpo** (começar do zero), use `--wipe`:

```bash
$ coletor down --wipe
```

> ⚠️ **Atenção: `--wipe` apaga tudo de forma permanente**
> Além do banco de dados, ele apaga a pasta de dados do seu usuário (a da tabela da [seção 4](#4-configuração-inicial)) por inteiro: os arquivos extraídos, as planilhas que você enviou, os registros de funcionamento (logs) e as preferências do Coletor — inclusive a porta salva pelo `--port`, que volta para a **8000**. Os backups feitos pelo `coletor update` também são apagados. O Coletor pede uma confirmação antes. Não há como desfazer, a não ser que você tenha um [backup](#fazer-backup-e-restaurar) guardado em outro lugar. Use apenas se tiver certeza de que não precisa mais de nada disso.

### Fazer backup e restaurar

O backup guarda **tudo o que o Coletor tem**, num único arquivo: o banco de dados (provedores, contratos, extrações, resultados) e a pasta de dados (arquivos extraídos, planilhas enviadas, logs). Com a stack ligada, rode:

```bash
$ coletor backup
```

O arquivo é criado na pasta onde você está, com a data e a hora no nome — por exemplo `coletor-backup-20261110-163000.tar.gz`. Para escolher o nome ou a pasta, informe o caminho:

```bash
$ coletor backup /caminho/para/meu-backup.tar.gz
```

> ⚠️ **Guarde o backup em local seguro e fora deste computador.** Ele contém as senhas e chaves de acesso cadastradas nos provedores de dados. O arquivo é criado legível só pelo seu usuário; mantenha assim ao copiá-lo. Um backup que fica só no mesmo disco não protege contra a perda desse disco.

Para restaurar, informe o arquivo:

```bash
$ coletor restore coletor-backup-20261110-163000.tar.gz
```

O Coletor confere o arquivo, pede uma confirmação, **substitui o banco e a pasta de dados atuais** pelo conteúdo do backup e religa a aplicação. O que foi feito depois do backup se perde. Se a restauração do banco falhar no meio, o banco atual fica como estava.

Funciona também para **levar o Coletor para outro servidor**: instale o Coletor no servidor novo, copie o arquivo para lá e rode o `coletor restore` — não é preciso rodar `coletor up` antes. A porta escolhida com `--port` não vem no backup: o servidor novo continua com a dele. Um backup feito numa versão anterior do Coletor também pode ser restaurado; a aplicação se ajusta ao subir.

> ℹ️ O backup é feito com a aplicação ligada. Se uma extração estiver gravando arquivos naquele instante, o arquivo dela pode ficar incompleto no backup. Para um backup garantido, faça-o quando não houver extração em andamento.

## 6. Solução de problemas

O Coletor verifica o ambiente antes de agir e, se algo estiver faltando, mostra uma mensagem clara. As mais comuns:

| Mensagem | O que fazer |
| --- | --- |
| `Docker não encontrado` | O Docker não está instalado. Volte à [seção 2](#2-instalar-o-docker). |
| `Docker daemon não está rodando` | O Docker está instalado mas desligado. No Windows/macOS, abra o **Docker Desktop**. No Linux, rode `sudo systemctl start docker`. |
| `permission denied` ao falar com o Docker | Seu usuário não está no grupo `docker`. Siga a [seção 2](#linux-servidor) (`usermod -aG docker`) e reabra a sessão. **Não** resolva isso rodando o `coletor` com `sudo`. |
| `plugin docker compose ausente` | Falta o plugin Compose. No Linux, reinstale pelo script oficial da [seção 2](#linux-servidor); no Windows/macOS, atualize o Docker Desktop. |
| `o serviço db não está rodando` | O `coletor backup` precisa da aplicação ligada. Rode `coletor up` e tente de novo. |
| `a stack NÃO foi atualizada, porque a troca do executável falhou` | Nada mudou: o programa e a aplicação seguem como estavam. O motivo aparece na mesma mensagem. Se foi falha na internet, rode `coletor update` de novo. Se não resolver, troque o executável à mão com os comandos que a mensagem mostra. |
| `a stack NÃO foi atualizada, porque o backup falhou` | A aplicação segue na versão em que estava, com os mesmos dados. O motivo aparece na mesma mensagem. Se for falta de espaço, libere espaço em disco e rode `coletor update` de novo. |
| `versão inválida` | O `--app-version` espera três números separados por ponto, como `1.21.0`. |
| `... já existe — escolha outro nome` | Já há um arquivo com esse nome. O `coletor backup` não sobrescreve arquivos; informe outro caminho. |
| `... não é um backup do coletor` | O arquivo informado ao `coletor restore` não foi gerado pelo `coletor backup` ou está corrompido (por exemplo, uma cópia que não terminou). Nada foi alterado. |
| `sem permissão para criar ...` | A pasta de dados do seu usuário não pôde ser criada. Verifique as permissões do seu diretório pessoal. Não use `sudo` — isso criaria os dados no perfil do root. |

> **Continua com problema?**
> Rode `coletor status` e `coletor logs` para ver o que os serviços estão reportando, e leve essas informações para o suporte técnico.

---

*Manual do Coletor — guia do usuário final.*
